# VN1000 datasheet

VN1000 is a virtual 1GbE Ethernet controller: one PCI function, one TX and one
RX descriptor ring, one MSI vector. This document describes the device as
implemented by `qemu-device/vnic.c`. `include/vnic_regs.h` holds the same
definitions as C constants, shared by the driver and the device, and its
comments refer to the section numbers here.

The engine backend (`driver/vnic-engine.c`) implements the same registers
inside the kernel. Its differences are listed in section 7.

## 1. Conventions

- Registers are 32-bit, little-endian, and must be accessed 4 bytes at a time
  on a 4 byte boundary.
- Access types:

| Type | Meaning |
|---|---|
| RO | Read only. Software must not write it |
| RW | Read and write |
| WO | Write only; reads return 0 |
| RC | Reading returns the value and clears it to 0 |
| RW1S | Writing 1 sets the bit, writing 0 does nothing |
| RW1C | Writing 1 clears the bit, writing 0 does nothing |

- The device ignores writes to `ID`, `VERSION`, `CAP`, `TDH` and `RDH`. It does
  not guard the other RO registers.
- **Defined, no effect** marks a name that exists in `vnic_regs.h` but that this
  revision does not act on.

## 2. PCI identity

| Item | Value |
|---|---|
| Vendor ID / Device ID | `0x1234` / `0x11E9` |
| Revision | `0x01` |
| Class code | `0x020000` (Ethernet controller) |
| BAR0 | 32-bit memory, non-prefetchable, 4 KiB: the registers in section 3 |
| Interrupt | MSI, 1 vector, 64-bit address capable. No INTx, no MSI-X |

The device is a conventional PCI device. Software must enable memory space for
BAR0, and bus mastering for DMA and MSI.

## 3. Register map

| Offset | Name | Type | Power-on | Description |
|---|---|---|---|---|
| `0x0000` | `ID` | RO | `0x564E3130` | Identity magic |
| `0x0004` | `VERSION` | RO | `0x00010000` | Version 1.0 |
| `0x0008` | `CAP` | RO | `0x00000001` | Capabilities |
| `0x0010` | `CTRL` | RW | 0 | Device control |
| `0x0014` | `STATUS` | RO | 0 | Defined, no effect |
| `0x0018` | `MAC_LO` | RW | device MAC | MAC bytes 0 to 3 |
| `0x001C` | `MAC_HI` | RW | device MAC, `AV` set | MAC bytes 4 and 5, valid bit |
| `0x0020` | `MAXFRM` | RW | 1518 | Largest frame accepted, in bytes |
| `0x0100` | `TDBAL` | RW | 0 | TX ring address, low 32 bits |
| `0x0104` | `TDBAH` | RW | 0 | TX ring address, high 32 bits |
| `0x0108` | `TDLEN` | RW | 0 | TX ring length in bytes |
| `0x010C` | `TDH` | RO | 0 | TX head, moved by the device |
| `0x0110` | `TDT` | RW | 0 | TX tail, moved by the driver; doorbell |
| `0x0200` | `RDBAL` | RW | 0 | RX ring address, low 32 bits |
| `0x0204` | `RDBAH` | RW | 0 | RX ring address, high 32 bits |
| `0x0208` | `RDLEN` | RW | 0 | RX ring length in bytes |
| `0x020C` | `RDH` | RO | 0 | RX head, moved by the device |
| `0x0210` | `RDT` | RW | 0 | RX tail, moved by the driver; doorbell |
| `0x0300` | `ICR` | RC | 0 | Pending interrupt causes |
| `0x0304` | `ICS` | WO | 0 | Raise causes from software |
| `0x0308` | `IMS` | RW1S | 0 | Enable causes; reads return the mask |
| `0x030C` | `IMC` | RW1C | 0 | Disable causes; reads return 0 |
| `0x0310` | `ITR` | RW | 0 | Defined, no effect (section 4.9) |
| `0x0400` | `STAT_TXPKTS` | RO | 0 | Frames transmitted |
| `0x0404` | `STAT_TXBYTES` | RO | 0 | Bytes transmitted |
| `0x0408` | `STAT_RXPKTS` | RO | 0 | Frames received |
| `0x040C` | `STAT_RXBYTES` | RO | 0 | Bytes received |
| `0x0410` | `STAT_TXDROP` | RO | 0 | TX frames rejected |
| `0x0414` | `STAT_RXDROP` | RO | 0 | RX frames rejected |

All other offsets are reserved.

## 4. Register details

### 4.1 ID

Always `0x564E3130`, ASCII "VN10". The driver checks it at probe and refuses to
bind if it differs.

### 4.2 VERSION

Bits 31:16 are the major version, bits 15:0 the minor version.

### 4.3 CAP

| Bit | Name | This revision |
|---|---|---|
| 0 | `MSI` | 1 |
| 1 | `MODER` (interrupt moderation) | 0 |
| 2 | `POLL` | 0, reserved |
| 3 | `CSUM` (checksum offload) | 0, reserved |

### 4.4 CTRL

| Bit | Name | Description |
|---|---|---|
| 0 | `EN` | Defined, no effect; `TXEN` and `RXEN` are the gates |
| 1 | `RST` | Reset the device. Clears itself; the other bits in the same write are ignored |
| 2 | `TXEN` | Allow TX |
| 3 | `RXEN` | Allow RX |
| 4 | `PROMISC` | Defined, no effect: the device never filters by address |

`RST` returns every register to its power-on value, including `MAC_LO` and
`MAC_HI`, and finishes before the write completes, so there is nothing to poll.
It is the only way for software to return `TDH` and `RDH` to 0. A QEMU system
reset, such as a guest reboot, does the same.

### 4.5 STATUS

`RUNNING` (bit 0) and `LINK_UP` (bit 1) are defined, but this revision never
sets them.

### 4.6 MAC_LO, MAC_HI

`MAC_LO` holds bytes 0 to 3 with byte 0 in bits 7:0. `MAC_HI` holds byte 4 in
bits 7:0, byte 5 in bits 15:8, and `AV` (address valid) in bit 31.

After a reset they hold the address given by `-device vnic,mac=...`, or QEMU's
default, with `AV` set. To change the address, write `MAC_LO` first and `MAC_HI`
with `AV` last. The device does not use the address for filtering.

### 4.7 MAXFRM and ring registers

`MAXFRM` is the largest frame the device accepts in either direction. The driver
sets it to MTU + 18 (14 byte Ethernet header, 4 byte FCS). The device never adds
or expects an FCS, so the 4 bytes are headroom. Every RX buffer must hold at
least `MAXFRM` bytes, since the device uses it as the RX buffer size. The
supported MTU range is 68 to 9000.

Each ring is an array of 16 byte descriptors (section 5):

- `TDBAL`/`TDBAH` and `RDBAL`/`RDBAH` hold the ring's DMA address, aligned to
  256 bytes.
- `TDLEN` and `RDLEN` hold its length in bytes. The number of descriptors is
  N = length / 16, a power of two from 8 to 4096.
- The device does not check these rules.
- The descriptors from head up to, but not including, tail belong to the device.
  Head equal to tail means it has none. The driver keeps one slot unused, so a
  full ring never looks empty.

Writing a tail register is the doorbell. A `TDT` write processes the TX ring
before the write completes. An `RDT` write resumes whatever was waiting for an
RX buffer (section 6.2).

### 4.8 ICR, ICS, IMS, IMC

| Bit | Name | Raised when |
|---|---|---|
| 0 | `TXDONE` | TX descriptors were completed |
| 1 | `RXAVAIL` | Frames were written to the RX ring |
| 2 | `RXEMPTY` | A frame could not be placed because no RX buffer is free (see below) |
| 3 | `ERR` | Never raised by the device; software can raise it with `ICS` |

`ICR` latches causes whether or not they are enabled. `IMS` and `IMC` set and
clear bits of one mask, so neither needs a read-modify-write. The device sends
the MSI when `ICR & IMS` is nonzero after a cause is raised or a mask bit is
set. A cause latched while masked therefore fires as soon as it is unmasked.

Reading `ICR` is the acknowledge. It does not change the mask.

With `loopback=off`, the net layer first asks the device whether it can receive
and queues the frame if not, which raises nothing. `RXEMPTY` is raised only when
the net layer hands over a queued frame and the ring is still full.

### 4.9 ITR

Reserved for a minimum interval between interrupts. `CAP.MODER` is 0 in this
revision and the register does nothing. The driver limits interrupts by masking
them while NAPI polls (section 6.3).

### 4.10 Statistics

32-bit counters that wrap, and that a reset clears. The driver adds their
changes to 64-bit totals.

A frame counts either as transmitted or in `STAT_TXDROP`, never both.
`STAT_TXDROP` counts TX frames shorter than an Ethernet header or longer than
`MAXFRM`. `STAT_RXDROP` counts frames from the network backend outside the same
limits. Running out of RX buffers drops nothing in the device.

## 5. Descriptors

TX and RX use the same 16 byte layout:

| Offset | Field | Size | TX | RX |
|---|---|---|---|---|
| 0 | `addr` | 8 | DMA address of the frame | DMA address of an empty buffer |
| 8 | `len` | 4 | Frame length, set by the driver | Bytes received, set by the device |
| 12 | `flags` | 2 | See 5.1 | See 5.2 |
| 14 | `status` | 2 | See 5.3 | See 5.3 |

One descriptor always describes one whole frame.

### 5.1 TX flags

`EOP`, `RS` and `IC` are defined, no effect. Every descriptor is treated as a
complete frame and always reports completion.

### 5.2 RX flags

`EOP` and `ERR` are defined, but the device never sets them.

### 5.3 Status

Bit 0 is `DD` (descriptor done).

| `DD` | Meaning |
|---|---|
| 0 | Handed to the device |
| 1 | Finished: the driver may free the TX buffer or read the RX frame |

The device sets `DD` last, after the frame and `len` are in place. The driver
must see `DD` set before it reads anything else, with a read barrier in between,
and clears `DD` before it hands the slot back.

## 6. Operation

### 6.1 Bring-up and shutdown

Probe: check `ID`, read the MAC address, allocate the rings.

Interface up:

1. Write the ring addresses and lengths, `MAXFRM` and the MAC address. A reset
   may have cleared them.
2. Install the interrupt handler.
3. Set `CTRL` to `TXEN | RXEN`.
4. Fill N - 1 RX descriptors with empty buffers and write `RDT`.
5. Enable the causes through `IMS`.

Interface down: write 0 to `CTRL`, read the final counters, then write
`CTRL.RST`.

### 6.2 Moving frames

**TX.** The driver fills descriptors and writes `TDT`, once for a whole burst if
it can. If `TXEN` is set, the device reads each descriptor and frame by DMA,
sends the frame, sets `DD`, advances `TDH`, and raises `TXDONE` once for the
pass.

Where a frame goes depends on the `loopback` property:

| | `loopback=on` (default) | `loopback=off` |
|---|---|---|
| A TX frame goes | Back into the RX ring, with the MAC and IPv4 addresses swapped | To the `netdev=` backend |
| TX runs when | `TXEN` and `RXEN` are both set | `TXEN` is set |
| No free RX buffer | TX stops at that descriptor and raises `RXEMPTY`; an `RDT` write resumes it | The QEMU net layer queues the frame; an `RDT` write, or setting `RXEN`, delivers it |

**RX.** The device writes the frame into the buffer at `RDH`, then `len` and
`DD`, advances `RDH` and raises `RXAVAIL`.

A failed DMA access ends the current pass. The device logs it as a guest error
and does not raise a cause for it.

### 6.3 Interrupts and NAPI

1. The device sends the MSI.
2. The handler reads `ICR`, which clears it.
3. The handler disables `TXDONE`, `RXAVAIL` and `RXEMPTY` through `IMC` and
   schedules NAPI.
4. The poll handles both rings. When it has caught up, it enables the causes
   again through `IMS`. Anything latched in the meantime fires at that point.

### 6.4 Changing the MTU

The driver allows it only while the interface is down, because the RX buffers
already posted are sized for the old MTU. The next open posts buffers of the new
size.

## 7. Engine backend differences

- Registers are an array in kernel memory, and a doorbell wakes a kthread
  instead of running the device inside the write.
- `addr` holds a kernel pointer instead of a DMA address.
- It is loopback only.
- `MAC_LO` and `MAC_HI` are 0 with `AV` clear after a reset, so the driver picks
  a random address.
- `MAXFRM` is stored but not enforced: only frames shorter than an Ethernet
  header count in `STAT_TXDROP`.
