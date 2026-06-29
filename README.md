# ZCU216 RF-ADC to SSD Capture — Project Overview

A verified design for capturing high-speed RF-ADC sample data on an **AMD Zynq
UltraScale+ RFSoC ZCU216** (XCZU49DR) and storing it on an external **1 TB SATA
SSD**. End to end: RFdc ADC → custom PL capture datapath → AXI DMA → DDR4 →
Linux → SSD.

> This is a public overview. The synthesizable RTL, testbenches, PetaLinux
> application, and full design document are kept private. **Available on request.**

---

## Problem

A single RF-ADC channel on the ZCU216 runs at up to 2.5 GSPS x 16-bit ≈ **5 GB/s**,
while a SATA SSD sustains only **~500 MB/s** — a ~10x mismatch. The design has to
(a) pick the right storage interface and (b) reduce the data rate before storage,
then move data reliably across clock domains into DDR and out to disk.

## Interface decision

| Interface | On ZCU216 | Sustained write | Verdict |
|-----------|-----------|-----------------|---------|
| **PS SATA (AHCI)** | On-board SATA connector | ~500–550 MB/s | **Chosen** — hardened controller, standard Linux storage stack |
| USB 3.0 + enclosure | Yes (PS USB3) | ~350–450 MB/s | Easiest, similar class |
| PCIe NVMe (PL GTY + NVMe host) | Via FMC+/GTY | >1 GB/s | Fastest, but heavy host-stack effort |

The SSD is driven by the PS hardened SATA controller under Linux; storage writes
are done in software, not raw RTL.

## Architecture

```
 RF in -> RF-ADC -> RFdc (DDC + decimation) -> AXI4-Stream
                                                   |
                                  PL capture datapath (custom RTL):
                                  decimator -> capture FSM -> CDC FIFO -> AXIS
                                                   |
                                          AXI DMA (S2MM) -> DDR4 ring buffer
                                                   |
                                  Linux app -> file on SATA SSD (AHCI)
```

## What I built

- **PL capture datapath (Verilog):** optional coarse decimator, an arm/trigger/
  length capture FSM with TLAST framing and overflow detection, a dual-clock
  gray-code CDC FIFO, and an AXI4-Lite control/status register block.
- **Rate-reduction strategy:** RFdc on-chip DDC/decimation as the primary
  mechanism, plus channel selection and triggered burst capture into DDR.
- **PetaLinux C application:** configures the capture block over AXI4-Lite,
  drives the AXI DMA via the `dma-proxy` interface, and streams completed
  buffers to a file on the mounted SSD (continuous and finite-burst modes).
- **Full documentation:** interface analysis, data-rate budget, RTL design,
  Vivado integration steps, and PetaLinux bring-up.

## Control interface (register map)

| Offset | Name | Access | Function |
|--------|------|--------|----------|
| 0x00 | CTRL | RW | ARM, CONTINUOUS, SOFT_TRIG |
| 0x04 | STATUS | RO | BUSY, DONE, OVERFLOW |
| 0x08 | SAMPLE_COUNT | RW | beats per trigger |
| 0x0C | DECIM | RW | decimation factor |
| 0x10 | CAPTURED | RO | beats captured |
| 0x14 | ID | RO | identification constant |

## Verification

Self-checking Verilog testbenches per module plus top-level and full-system
integration tests, automated with a runner (Icarus Verilog): **6/6 pass.**

Coverage includes fill-to-full FIFO behavior, decimation spacing, the capture
FSM (finite, wait-for-trigger, continuous, overflow, abort), AXI4-Lite register
access, and end-to-end capture with re-arm.

**Two real RTL bugs were found and fixed by the suite:**
1. A combinational loop on the FIFO full flag that oscillated only when the FIFO
   filled — the exact backpressure/overflow case — fixed by registering the
   full/empty flags (Cummings style).
2. A capture controller that re-armed while ARM was held high and wiped status
   before software could read it — fixed with edge-triggered ARM and a hold-until-
   disarm DONE state.

## Tech

`Verilog` · `RFSoC / RFdc` · `AXI4-Lite` · `AXI4-Stream` · `AXI DMA` · `CDC` ·
`Vivado` · `PetaLinux` · `C` · `Icarus Verilog` · `SATA / AHCI`

---

*Full RTL, testbenches, the PetaLinux application, and the complete PDF design
document are private and available on request.*
