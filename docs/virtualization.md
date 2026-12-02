# Light OS — Virtualization

## Running a VM inside Light OS (QEMU/KVM)

Install QEMU via a Porteus module. KVM acceleration requires that your CPU supports virtualisation extensions (Intel VT-x / AMD-V) and the kernel module is loaded.

```bash
# Check KVM availability
lscpu | grep -i virtualization
ls /dev/kvm

# Install QEMU module, then create a disk image
qemu-img create -f qcow2 /path/to/disk.qcow2 20G

# Boot from an ISO
qemu-system-x86_64 \
    -enable-kvm \
    -m 2048 \
    -smp 2 \
    -hda /path/to/disk.qcow2 \
    -cdrom /path/to/install.iso \
    -boot d \
    -vga virtio \
    -net nic -net user
```

**RAM consideration:** VMs need RAM. Light OS running in copy2ram mode gives you the most RAM budget for VMs, but requires the ISO size + VM RAM + overhead.

## Running Light OS inside a VM (testing)

For testing Light OS itself, use:

**QEMU with SeaBIOS (BIOS mode):**
```bash
qemu-system-x86_64 -m 1024 -cdrom LightOS-v1.0-x86_64.iso -boot d
```

**QEMU with OVMF (UEFI mode):**
```bash
qemu-system-x86_64 -m 1024 \
    -bios /usr/share/ovmf/OVMF.fd \
    -cdrom LightOS-v1.0-x86_64.iso -boot d
```

**VirtualBox:**
Create a new VM, type Linux/Other Linux (64-bit), mount the ISO as optical drive, start. Disable Secure Boot in VM settings.

## USB passthrough to VM

Pass a physical USB stick into a QEMU VM:
```bash
# Find vendor:product ID
lsusb
# e.g. 0781:5581

qemu-system-x86_64 ... \
    -usb -device usb-host,vendorid=0x0781,productid=0x5581
```

## Performance notes

- KVM provides near-native performance for CPU-bound workloads.
- RAM is shared between the host session and VMs — ensure enough RAM for both.
- USB 2.0 sticks are slow for VM disk images; use a RAM disk or a fast external SSD.
