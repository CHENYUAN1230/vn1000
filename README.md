# vn1000

A virtual 1GbE NIC built from scratch: a QEMU PCI device and its Linux driver,
written against each other. The driver is `vnic`, and it drives the VN1000 the
way `igb` drives the I210: real MMIO, DMA descriptor rings, MSI interrupts and
NAPI. Over a tap interface, the guest exchanges real traffic with the host.

## Results

Guest traffic over tap0 before and after the performance work of the last phase,
median of five runs in one session:

| | Before | After | |
|---|---|---|---|
| TCP, guest sends | 16 Mbit/s | **414 Mbit/s** | ×26 |
| TCP, guest receives | 262 Mbit/s | **434 Mbit/s** | ×1.7 |
| 64 byte UDP, guest sends, 4 streams | 3318 pkt/s | **8984 pkt/s** | ×2.7 |

The gain comes from fewer VM exits per packet: one doorbell per burst of frames,
and interrupts masked while NAPI polls. The test VM runs under nested
virtualization, where each exit costs tens of microseconds, so the ratios say
more than the absolute numbers.

**[Results page](https://chenyuan1230.github.io/vn1000/results.html)**: all
measurements, the functional tests, three bugs worth reading about, and the
limits.

## Architecture

[![VN1000 architecture in tap mode](docs/architecture.svg)](https://chenyuan1230.github.io/vn1000/architecture.html)

The PCI backend in tap mode; the numbers are the steps of one frame in each
direction. The
**[interactive version](https://chenyuan1230.github.io/vn1000/architecture.html)**
switches between backends and device modes and explains each step.

- The driver runs in the guest (L2). The device it drives is code inside the
  QEMU process on the development machine (L1), outside the guest.
- MMIO and MSI carry the signals, DMA carries the frames.
- `vnic-core.c` reaches the hardware only through `include/vnic-hal.h`. One of
  two backends sits behind it, chosen at build time: `vnic-pci.c` for the QEMU
  device, or `vnic-engine.c`, which plays the device with a kernel thread and
  needs no VM.

The registers and descriptors are described in the
[datasheet](docs/vn1000-datasheet.md).

## Quick start

The engine backend runs on any Linux machine with kernel headers installed:

```bash
cd driver
make
sudo insmod vnic.ko
sudo ip link set vnic0 up
sudo ip addr add 10.1.0.1/24 dev vnic0
sudo ip neigh replace 10.1.0.2 lladdr 02:00:00:00:00:02 dev vnic0 nud permanent
ping -c 5 10.1.0.2                     # the device sends every frame back
```

The PCI backend needs [QEMU built with the device](docs/running.md#pci-backend).
Then build the driver for it, and let the script boot the test VM and check
traffic in both directions:

```bash
cd driver
make clean && make VNIC_BACKEND=pci && make raw_flood
cd ../nested-vm
sudo cat /boot/vmlinuz-$(uname -r) > vmlinuz   # the VM boots this machine's kernel
KVM=1 ./test-tap.sh
```

[`docs/running.md`](docs/running.md) covers building QEMU, the test VM, tap mode,
the test scripts and the benchmark.

## Layout

```
driver/        the Linux driver: vnic-core.c and the two backends
qemu-device/   the QEMU device model
include/       register spec shared by both sides, and the HAL interface
nested-vm/     scripts that boot the test VM, run the tests and the benchmark
docs/          architecture, datasheet, how to build and run
test-logs/     what each phase built, how it was tested, the bugs found
```

## Background

The rings and NAPI code started in
[`vnic-l1`](https://github.com/CHENYUAN1230/vnic-l1), a software-only prototype
with no PCI or DMA. This repo put that code behind the HAL, moved it to a real
PCI device, and developed it further in six phases, recorded in
[`test-logs/`](test-logs).

## License

GPL-2.0, see [`LICENSE`](LICENSE).
