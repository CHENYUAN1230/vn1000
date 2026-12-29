# Test logs

The project was built in six phases. Each log records what was built, how it
was tested, and the bugs the tests found.

| Phase | Scope | Log |
|---|---|---|
| 1 | HAL split: register/DMA seam extracted, engine + `ICR`/`ICS`/`IMS`/`IMC` semantics moved behind an in-kernel backend; datapath unchanged; prototype test suite re-runs green | [`Phase1_test.md`](Phase1_test.md) |
| 2 | QEMU PCI device (QOM, vendor/device ID, BAR0 MMIO, `msi_init`) + `pci_driver` probe (`pcim_iomap`, `pci_alloc_irq_vectors` MSI, `request_irq`); self-built QEMU 9.1.3; `lspci` sees the device, `readl` reads it over real MMIO, a device-raised MSI reaches the ISR | [`Phase2_test.md`](Phase2_test.md) |
| 3 | DMA datapath: `dma_alloc_coherent` rings, `dma_map_single` buffers, real MSI ISR → `napi_schedule`, `register_netdev`; QEMU device does IP-swap loopback internally so the full test methodology re-runs over real DMA/MMIO/MSI | [`Phase3_test.md`](Phase3_test.md) |
| 4 | Real `tap` backend: device TX `qemu_send_packet`, RX `can_receive`/`receive`; ping guest ↔ host, `tcpdump` on the tap | [`Phase4_test.md`](Phase4_test.md) |
| 5 | Finalize the netdev: full device reset (`CTRL.RST` and QEMU system reset return the device to power-on state, the driver reprograms it on every open); a stable MAC loaded from the device (`MAC_LO`/`MAC_HI`); 64-bit software-accumulated stats; a repeatable tap-mode test script | [`Phase5_test.md`](Phase5_test.md) |
| 6 | Performance and test tooling: `perf kvm stat` exit profiling; TX doorbell batched with BQL + `xmit_more`; the ISR masks interrupts before scheduling NAPI; rejected TX frames counted as TX drops only; scripted loopback tests and throughput benchmark; engine backend reload crash fixed with the QEMU device's interrupt model | [`Phase6_test.md`](Phase6_test.md) |

The checks that can be automated are scripts in [`nested-vm/`](../nested-vm);
[`docs/running.md`](../docs/running.md) explains how to run them.
