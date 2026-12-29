# Building and running

- [Engine backend](#engine-backend): no VM or QEMU needed
- [PCI backend](#pci-backend): QEMU, the test VM, loopback mode
- [Tap mode](#tap-mode): a real host on the other end
- [Test scripts](#test-scripts)
- [Measuring throughput](#measuring-throughput)

The backend is chosen at build time with `make VNIC_BACKEND=engine|pci`, default
`engine`. `make DEBUG=y` enables the `PDEBUG()` trace macro. Run `make clean`
when you switch backends; it also deletes `raw_flood`, so rebuild that with
`make raw_flood`.

## Engine backend

The device is a kthread inside the module, so this runs on any Linux machine
with kernel headers installed.

```bash
cd driver
make
sudo insmod vnic.ko
sudo ip link set vnic0 up
sudo ip addr add 10.1.0.1/24 dev vnic0
sudo ip neigh replace 10.1.0.2 lladdr 02:00:00:00:00:02 dev vnic0 nud permanent
ping -c 5 10.1.0.2

sudo ip link set vnic0 down
sudo rmmod vnic
```

The engine swaps the Ethernet and IPv4 addresses and sends each frame back, so
the ping to `10.1.0.2` is answered by the machine itself. The static neighbour
entry stands in for the ARP reply of a peer that does not exist.

## PCI backend

The device is part of QEMU, so this needs a QEMU build that contains it and a VM
to load the driver in.

**1. Build QEMU with the device.** The project uses QEMU 9.1.3 in `~/qemu`. Copy
the device in and register it as described at the end of
[`qemu-device/vnic.c`](../qemu-device/vnic.c), then build. The scripts expect the
binary at `~/qemu/build/qemu-system-x86_64`; set `QEMU_SRC` for the test scripts
or `QEMU_BIN` for `run.sh` if yours is elsewhere.

**2. Build the driver.**

```bash
cd driver
make clean
make VNIC_BACKEND=pci
make raw_flood
```

**3. Prepare the VM.** It boots this machine's own kernel with a busybox
initramfs, so there is no disk image to install.

```bash
cd ../nested-vm
sudo cat /boot/vmlinuz-$(uname -r) > vmlinuz   # again after each kernel update
./build-initramfs.sh                           # packs busybox, vnic.ko, raw_flood, and iperf3 if installed
```

**4. Boot it.** `KVM=1` uses KVM instead of emulating the CPU. Other options are
in the header of [`run.sh`](../nested-vm/run.sh). `Ctrl-a x` quits.

```bash
KVM=1 ./run.sh -device vnic
```

Inside the VM:

```bash
insmod /vnic.ko                        # prints: VN1000 found over MMIO, ID=0x564e3130
ip link set vnic0 up
ip addr add 10.1.0.1/24 dev vnic0
arp -s 10.1.0.2 02:00:00:00:00:02      # busybox ip neigh has no add or replace
ping -c 5 10.1.0.2
```

By default the device returns every frame to the guest (`loopback=on`), so this
behaves like the engine backend, but over real MMIO, DMA and MSI.

## Tap mode

With `loopback=off` the device connects to a tap interface on the host. ARP and
ping then work against the host's real network stack.

```bash
cd nested-vm
./setup-tap.sh                         # creates tap0 at 10.1.0.2/24; again after a host reboot
KVM=1 ./run.sh -netdev tap,id=n0,ifname=tap0,script=no,downscript=no \
               -device vnic,loopback=off,netdev=n0
```

Inside the VM:

```bash
insmod /vnic.ko
ip link set vnic0 up
ip addr add 10.1.0.1/24 dev vnic0
ping -c 5 10.1.0.2                     # the host
```

On the host, `ping 10.1.0.1` reaches the guest, and `sudo tcpdump -i tap0 -e -n`
shows both directions. The MAC address comes from the device,
`52:54:00:12:34:56` unless `-device vnic,mac=...` sets another, so it stays the
same across guest reboots.

## Test scripts

Each script boots the VM, prints PASS or FAIL per check, and exits with 0 only if
every check passes. They need sudo. Before each run they check that the VM kernel
and QEMU match the repo, and repack the initramfs around the current
`driver/vnic.ko`.

```bash
cd nested-vm
KVM=1 ./test-loopback.sh               # either backend, whichever vnic.ko was built for
KVM=1 ./test-tap.sh                    # PCI backend only
```

| Script | Checks |
|---|---|
| `test-loopback.sh` | Ping sizes, fragmented ping, MTU range, down/up, raw flood, BQL accounting, TX drop counting, `rmmod` while up, repeated reloads, clean `dmesg` |
| `test-tap.sh` | Stable MAC, ping both ways, down/up, a flood from the host, the host's neighbour entry, frames queued while the guest is down, TX drop counting |

## Measuring throughput

`bench-tap.sh` runs iperf3 between the host and the guest over tap0: TCP both
ways, 64 byte UDP with 1 and 4 streams, and UDP at fixed rates. It prints every
run and the median, with interrupt rates and drop counts. Install `iperf3` on the
host first.

```bash
cd nested-vm
KVM=1 ./bench-tap.sh                   # the driver in the working tree
KVM=1 REV=07ab85f ./bench-tap.sh       # the driver at another commit
KVM=1 MTU=9000 TESTS="tcp-tx tcp-rx" ./bench-tap.sh
```

Use `KVM=1`; without it, CPU emulation dominates the result. The numbers depend
on the host, so compare versions back to back in one session.
