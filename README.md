# ZCU216 RF-ADC to SSD Capture — Project Overview

A verified design for capturing high-speed RF-ADC sample data on an **AMD Zynq
UltraScale+ RFSoC ZCU216** and storing it on an external **1 TB SATA SSD** —
spanning custom programmable-logic capture, AXI DMA, and a Linux capture
application.

## Highlights
- Complete acquisition path from the RF-ADC to a mounted SSD filesystem.
- Chose the on-board SATA (AHCI) storage path after analyzing throughput
  trade-offs against USB 3.0 and PCIe NVMe.
- Addressed the large gap between raw ADC data rate and SSD write bandwidth via a
  rate-reduction strategy (decimation, channel selection, triggered burst capture).
- Custom PL capture datapath plus a PetaLinux userspace application that streams
  to disk in continuous and finite-burst modes.
- Fully verified with self-checking simulation (6/6 tests passing); verification
  caught and fixed two real RTL defects before hardware bring-up.

## Tech & skills
`Verilog` · `RFSoC / RFdc` · `AXI4-Stream` · `AXI DMA` · `clock-domain crossing` ·
`Vivado` · `PetaLinux` · `C` · `SATA / AHCI` · `Icarus Verilog`

---
*Public overview only. The RTL, testbenches, PetaLinux application, and full PDF design document are private and available on request.*
