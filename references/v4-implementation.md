# Kata Containers + GPU Passthrough: Full Implementation Guide (v4)

> Proven on: Ubuntu 24.04 + RTX 3080 + Kata 3.29.0
> Result: `nvidia-smi` running inside Kata microVM container

---

## 0. Architecture

```
[Host OS — Ubuntu 24.04, NO NVIDIA driver]
    └─ vfio-pci holds only 01:00.0 (VGA)
    └─ 01:00.1 (Audio) removed from PCI tree
        └─ containerd + kata-runtime
            └─ Kata microVM (QEMU/q35)
                ├─ guest kernel (vmlinuz-nvidia-gpu.container)
                ├─ nvidia.ko pre-installed in guest image
                └─ container (CUDA image)
                    └─ nvidia-smi ✓
```

## 1. BIOS Prerequisites

| Setting | Required Value |
|---------|---------------|
| VT-d (Intel) or AMD-Vi | **Enabled** |
| Above 4G Decoding | **Enabled** — 3080 needs 64-bit BAR space |
| Resizable BAR | Optional (can enable for performance) |
| Secure Boot | **Disabled** — nvidia.ko in guest needs to load |
| Display output | Use iGPU or separate "stub" card — 3080 must not own display |

## 2. Base Packages

```bash
apt update
apt install -y pciutils curl jq
```

## 3. Enable IOMMU + Blacklist NVIDIA on Host

Edit `/etc/default/grub`:

```bash
# Intel CPU:
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_iommu=on iommu=pt modprobe.blacklist=nouveau,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm,snd_hda_intel"

# AMD CPU:
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash amd_iommu=on iommu=pt modprobe.blacklist=nouveau,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm,snd_hda_intel"
```

Write `/etc/modprobe.d/blacklist-nvidia-audio.conf`:

```
blacklist nouveau
blacklist nvidia
blacklist nvidia_drm
blacklist nvidia_modeset
blacklist nvidia_uvm
blacklist snd_hda_intel
options nouveau modeset=0
```

Apply:
```bash
update-grub
```

## 4. Bind Only the VGA Function to vfio-pci

Find the GPU's PCI addresses:
```bash
lspci -nn | grep -i nvidia
# Example output:
# 01:00.0 VGA [0300]: NVIDIA GA102 [RTX 3080] [10de:2206]
# 01:00.1 Audio [0403]: NVIDIA GA102 HD Audio [10de:1aef]
```

Write `/etc/modprobe.d/vfio.conf` — **only VGA, not audio**:
```
options vfio-pci ids=10de:2206
softdep nvidia pre: vfio-pci
softdep nvidia_drm pre: vfio-pci
```

Add VFIO modules to early initramfs (`/etc/initramfs-tools/modules`):
```
vfio
vfio_iommu_type1
vfio_pci
```

Apply and reboot:
```bash
update-initramfs -u -k all
reboot
```

## 5. Remove the Audio Function (Post-reboot)

The audio function shares an IOMMU group with the GPU. Since we only bind VGA to vfio-pci, we must remove the audio function from the PCI tree entirely:

```bash
echo 1 > /sys/bus/pci/devices/0000:01:00.1/remove
```

Make it persistent:
```bash
cat > /etc/systemd/system/remove-gpu-audio.service << 'EOF'
[Unit]
Description=Remove GPU HDMI audio from PCI tree
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo 1 > /sys/bus/pci/devices/0000:01:00.1/remove'

[Install]
WantedBy=multi-user.target
EOF

systemctl enable --now remove-gpu-audio.service
```

## 6. Verify Host State

All three must pass before proceeding:

```bash
# IOMMU is active
dmesg | grep -E 'DMAR|IOMMU' | head

# vfio-pci holds the GPU
lspci -nnk -d 10de:2206
# Expected: Kernel driver in use: vfio-pci

# Audio function is gone
lspci -nn | grep -i nvidia
# Expected: only 01:00.0, no 01:00.1

# No nvidia.ko on host
lsmod | grep nvidia   # must be empty
```

## 7. Install Kata 3.29.0 Static Package

```bash
cd /root
wget https://github.com/kata-containers/kata-containers/releases/download/3.29.0/kata-static-3.29.0-amd64.tar.zst
tar --zstd -xvf kata-static-3.29.0-amd64.tar.zst -C /
```

Verify NVIDIA assets are present:
```bash
ls -l \
  /opt/kata/bin/containerd-shim-kata-v2 \
  /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu.toml \
  /opt/kata/share/kata-containers/vmlinuz-nvidia-gpu.container \
  /opt/kata/share/kata-containers/kata-containers-nvidia-gpu.img
```

Check Kata health:
```bash
export PATH=/opt/kata/bin:$PATH
kata-runtime check
```

## 8. Install containerd

```bash
apt install -y containerd
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
systemctl enable --now containerd
```

Make containerd find the Kata shim (systemd drops `/opt/kata/bin` from PATH):
```bash
mkdir -p /etc/systemd/system/containerd.service.d
cat > /etc/systemd/system/containerd.service.d/10-kata-path.conf << 'EOF'
[Service]
Environment="PATH=/opt/kata/bin:/opt/kata/runtime-rs/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
EOF
systemctl daemon-reload && systemctl restart containerd
```

Smoke test — plain Kata without GPU:
```bash
ctr -n default images pull docker.io/library/alpine:latest
ctr -n default run --rm --runtime io.containerd.kata.v2 \
  docker.io/library/alpine:latest smoke-test uname -r
# The kernel version shown must differ from host's `uname -r`
```

## 9. Create ctr-Compatible Kata NVIDIA Config

The official NVIDIA config assumes Kubernetes (kubelet socket). For bare `ctr`, two changes are needed:

```bash
cp /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu.toml \
   /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml

# Disable kubelet dependency
sed -i 's#^pod_resource_api_sock = .*#pod_resource_api_sock = ""#' \
  /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml

# Use less RAM for initial validation
sed -i 's/^default_memory = .*/default_memory = 4096/' \
  /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml
```

Verify:
```bash
grep -E 'default_memory =|pod_resource_api_sock =' \
  /opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml
# Expected:
# default_memory = 4096
# pod_resource_api_sock = ""
```

## 10. Create the Runtime Wrapper

```bash
cat > /usr/local/bin/containerd-shim-kata-qemu-nvidia-gpu-ctr-v2 << 'EOF'
#!/bin/sh
export KATA_CONF_FILE=/opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml
exec /opt/kata/bin/containerd-shim-kata-v2 "$@"
EOF
chmod +x /usr/local/bin/containerd-shim-kata-qemu-nvidia-gpu-ctr-v2
```

## 11. Enable vsock

Kata communicates with the guest agent over vsock. Without it, every container fails immediately:
```
host system doesn't support vsock: stat /dev/vhost-vsock: no such file or directory
```

```bash
modprobe vsock
modprobe vhost_vsock
modprobe vmw_vsock_virtio_transport

cat > /etc/modules-load.d/kata-vsock.conf << 'EOF'
vsock
vhost_vsock
vmw_vsock_virtio_transport
EOF
```

Verify:
```bash
ls -l /dev/vhost-vsock
```

## 12. Get GPU IOMMU Group Number

```bash
GID=$(basename "$(readlink /sys/bus/pci/devices/0000:01:00.0/iommu_group)")
echo "IOMMU group: $GID"
ls /dev/vfio/${GID}
```

## 13. Run nvidia-smi

```bash
ctr -n default images pull docker.io/nvidia/cuda:12.4.1-base-ubuntu22.04

GID=$(basename "$(readlink /sys/bus/pci/devices/0000:01:00.0/iommu_group)")
ctr -n default run --rm \
  --runtime io.containerd.kata-qemu-nvidia-gpu-ctr.v2 \
  --device /dev/vfio/${GID} \
  docker.io/nvidia/cuda:12.4.1-base-ubuntu22.04 \
  gpu-test-$(date +%H%M%S) nvidia-smi
```

**Pass criteria:** Standard `nvidia-smi` table with RTX 3080 listed.
- Driver Version: 590.48.01 (or the version bundled in the guest image)
- CUDA Version: 13.1

## 14. Quick Recap (already-set-up environment)

```bash
echo 1 > /sys/bus/pci/devices/0000:01:00.1/remove
modprobe vsock vhost_vsock vmw_vsock_virtio_transport
GID=$(basename "$(readlink /sys/bus/pci/devices/0000:01:00.0/iommu_group)")

ctr -n default run --rm \
  --runtime io.containerd.kata-qemu-nvidia-gpu-ctr.v2 \
  --device /dev/vfio/${GID} \
  docker.io/nvidia/cuda:12.4.1-base-ubuntu22.04 \
  test-$(date +%H%M%S) nvidia-smi
```

## 15. Files Created

| File | Purpose |
|------|---------|
| `/etc/modprobe.d/vfio.conf` | Binds VGA function to vfio-pci |
| `/etc/modprobe.d/blacklist-nvidia-audio.conf` | Prevents nvidia/audio on host |
| `/etc/modules-load.d/kata-vsock.conf` | Loads vsock at boot |
| `/etc/systemd/system/remove-gpu-audio.service` | Removes audio function at boot |
| `/opt/kata/share/defaults/kata-containers/configuration-qemu-nvidia-gpu-ctr.toml` | ctr-compatible Kata config |
| `/usr/local/bin/containerd-shim-kata-qemu-nvidia-gpu-ctr-v2` | Shim wrapper pointing to ctr config |

## 16. Rollback

```bash
echo "0000:01:00.0" | tee /sys/bus/pci/drivers/vfio-pci/unbind
# Remove blacklists, vfio.conf, reinstall nvidia driver normally
```

## 17. Scaling to 32-GPU VMs

1. `pcie_root_port = 64` (32 GPUs × 2 functions each)
2. Switch to 1GB hugepages: `default_hugepagesz=1G hugepagesz=1G hugepages=N`
3. QEMU ≥ 8.2 — older versions have a concurrency bug with multiple simultaneous VFIO devices
4. Add explicit `pcie-root-port` BAR reserves for NVIDIA display-class devices: `pref64-reserve=16G mem-reserve=64M`
5. Align vCPU NUMA topology to the NUMA node of the GPUs being passed through

**NEVER split an HGX/NVSwitch full-mesh machine.** NVSwitch fabric manager must see all GPUs for NVLink P2P topology; splitting destroys NCCL all-reduce performance.
