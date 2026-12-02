# Light OS — Performance Guide

## USB stick performance matters most

Light OS runs partly from the USB stick (default mode) or entirely from RAM (copy2ram mode). USB write speed determines how long the installer takes; USB read speed determines how fast the live session runs.

## Install time benchmarks

| USB stick | Bus | Write speed | Install time |
|-----------|-----|-------------|-------------|
| Samsung FIT Plus 64 GB | USB 3.1 | ~200 MB/s | ~5 seconds |
| Generic USB 3.0 32 GB | USB 3.0 | ~40–80 MB/s | ~15–25 seconds |
| SanDisk Cruzer Fit 32 GB | USB 2.0 | ~25 MB/s | ~30 seconds |
| Generic USB 2.0 64 GB (Temu) | USB 2.0 | ~8 MB/s | ~90 seconds |

Times are for LIVE with persistence. EXT4 install is similar.

## Runtime performance

For daily use, **random read speed** matters more than sequential:

```bash
# Benchmark a USB stick's random read (run as root on the target device)
fio --name=randread --ioengine=libaio --rw=randread --bs=4k \
    --numjobs=1 --iodepth=32 --filename=/dev/sdX --direct=1 \
    --size=128m --runtime=10 --time_based
```

A USB 3.1 stick (Samsung FIT Plus 64 GB) achieves ~8000–12000 IOPS on 4K random reads. A USB 2.0 stick typically achieves 500–1500 IOPS.

## Copy2RAM mode

Copying to RAM at boot takes longer (time = ISO size / USB read speed ≈ 1.2 GB / speed) but after that the USB stick is not accessed and can be removed. Desktop performance is then limited only by RAM speed.

Use copy2ram when:
- Running CPU/RAM-intensive workloads
- The USB stick is USB 2.0 (bottlenecks disk-heavy tasks)
- You need to free the USB port after boot

## IOMMU passthrough

`iommu=pt` (default in Light OS) enables IOMMU in passthrough mode. On hardware that supports it, this reduces DMA remapping overhead for USB I/O, giving a small but measurable improvement on IOMMU-capable systems (most modern x86_64).

## Swap

Light OS disables swap by default (`noswap` in `cmdline.txt`). This prevents the USB stick from being used as swap, which would severely degrade performance and wear out flash storage.

If you genuinely need swap (e.g. compiling on a 1 GB RAM machine), use `zram` instead:

```bash
modprobe zram
echo lzo > /sys/block/zram0/comp_algorithm
echo 512M > /sys/block/zram0/disksize
mkswap /dev/zram0
swapon /dev/zram0 -p 100
```

This compresses swap in RAM rather than writing to the stick.

## Benchmarking install performance accurately

The `DEVEL_ZEROING=1` trick described in [Kiosk Mode](kiosk-guide.md) resets the stick for a clean test. Use `iotop` to confirm EXT4 finalisation is complete before measuring first-boot time.
