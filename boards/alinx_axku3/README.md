# ALINX AXKU3 (PCIe card)

The ALINX AXKU3 is a PCIe Gen3 x8 card that carries an AMD Kintex UltraScale+ XCKU3P-2FFVB676I on the ACKU3 core board, with 2 GB of DDR4 (two x16 devices, 32 bits) and a 12 V supply. This folder builds the CA core as a PCIe accelerator for it, after `boards/xdma_template` and in the same way as `boards/alinx_axau25`: the host moves frames by DMA through the board's DDR4 and controls the core through the XDMA AXI-Lite BAR (`docs/figures/system_pcie.png` shows the system).

**Status: built, not tried on hardware.** Everything here was written from the ALINX user manuals (ACKU3 core board and AXKU3, both Rev 1.1, as published by the distributor Platan) without the board, and checked against ALINX's own AXKU3 user guide (Chinese, REV1.0, from alinx.com): all 78 pins that `axku3.xdc` places agree with its DDR4, clock, PCIe and LED tables. `tests/test_boards_static.py` checks that the constraints place every exported pin exactly once on the pin the manuals give, and that `build.tcl` runs through a Tcl interpreter with stub Vivado commands for both clocking options. Vivado 2026.2 builds the design to a bitstream and flash image with every timing constraint met (see Build); the hardware has not been tried.

## Files

* `build.tcl` - creates the Vivado project and block design (XDMA, DDR4 controller, two SmartConnects, clocking wizard, the core through `boards/xdma_template/ca_core_xdma.v`), then synthesises, implements and writes the bitstream and the QSPI flash image.
* `axku3.xdc` - pins, I/O standards and configuration settings; `build.tcl` adds the clock groups (`build/alinx_axku3/clocks.xdc`), which depend on the clocking option.

## Board facts used

| Item | Value | Manual |
|---|---|---|
| FPGA | XCKU3P-2FFVB676I (Vivado part `xcku3p-ffvb676-2-i`): 163k LUTs, 325k flip-flops, 12.7 Mb of block RAM, 1,368 DSP slices, 16 GTY | ACKU3 1.2, Table 1 |
| PCIe | Gen3 x8 edge connector: lanes 0 to 3 on GTY quad 225 (lane 0 on the quad's channel 3), lanes 4 to 7 on quad 224; 100 MHz reference clock from the slot on MGTREFCLK0_225 (V7/V6); PERST# on T19 | AXKU3 3.2, Table 11 |
| DDR4 | two Micron MT40A512M16LY-062E (8 Gb, x16) on banks 66 and 67, 32 bits, up to 2666 MT/s | ACKU3 1.3, Tables 2 and 3 |
| Clocks | 200 MHz DDR4 reference on K22/K23 (bank 66), and a second 200 MHz oscillator on AC13/AC14 (bank 84), not used here | ACKU3 1.5, Table 6 |
| Flash | two Micron MT25QU256 (256 Mb, 1.8 V): the first on the configuration pins of bank 0, the second with its data pins on bank 65 | ACKU3 1.4, Table 5 |
| LEDs | LED1 on J12, LED2 on H14 (LED3 F13, LED4 H12), active high, bank 87 | AXKU3 3.9, Table 19 |
| Keys | KEY1 to KEY4 on J14, J15, J13, H13, active low (not used) | AXKU3 3.9, Table 19 |
| UART | CP2102 USB-UART on a mini-USB port: FPGA receive AE15, transmit AD15 (not used) | AXKU3 3.6, Table 16 |
| JTAG | 10-pin header | AXKU3 3.10 |
| Power | 12 V, from the PCIe slot or an external adapter | AXKU3 3.11 |

The bank voltages follow from ALINX's user guide: the 40-pin header on bank 86 defaults to 3.3 V and banks 84, 86 and 87 share one supply (`VCCO_84_86_87_ADJ`), so the LEDs are constrained as LVCMOS33; the FMC signals on banks 64 and 65 default to 1.8 V, so PERST# (bank 65) is constrained as LVCMOS18. The AXKU3 manual's overview calls the module's FPGA an XCKU5P once; every other mention, including the ACKU3 manual, says XCKU3P.

## Design

* **PCIe**: XDMA in memory-mapped mode, Gen3 x8, 256-bit AXI at 250 MHz, one H2C and one C2H channel, a 64 KB AXI-Lite BAR for the registers, and `pass_done` as user interrupt 0.
* **DDR4**: the DDR4 controller IP at 2400 MT/s (the manual allows 2666), referenced to the 200 MHz DDR4 clock, with a 256-bit AXI4 slave on its 300 MHz user clock. Vivado 2026.2's IP lists the board's MT40A512M16LY-062E only in its slower speed bin, so `build.tcl` selects MT40A512M16LY-075: the same device with equal or looser timings, safe for the faster chip at 2400 MT/s. The IP takes the reference period as a multiple of the 833 ps memory clock, so 200 MHz is entered as 4998 ps.
* **Data width**: the core's memory port is 256 bits wide, the width of both the XDMA and the DDR4 AXI ports, so the SmartConnects need no width converters. The line buffer needs 4 RAMB36 per row slot at this width and one slot more than the window height: 112 RAMB36 for the 27 x 27 window of `configs/lenia_orbium.json` (measured), and so 152 for a 37 x 37 window, of the device's 360.
* **Clocks**: the core's AXI side runs on the XDMA user clock (250 MHz) and the engine at 200 MHz from a clocking wizard on the same clock. If the AXI side misses 250 MHz, the second build argument gives it a clock of its own (for example 125 MHz).
* **Memory map**: frame buffers at 0x0000_0000 and 0x1000_0000 of the DDR4 (the host CLI's defaults); registers at 0x0 of BAR 0.
* **LEDs**: LED1 lights when the DDR4 is calibrated, LED2 when the PCIe link is up.
* **Flash**: the image goes to the first flash only (SPIx4). The board wires the second flash for dual quad SPI (SPIx8), which halves the configuration time; see "When the board arrives".

## Build

The XCKU3P is in the free tier of Vivado: from Vivado 2026.1, AMD's tiered licensing lists the KU3P and KU5P under the free Basic tier (an annual licence with free renewal), and the release notes of earlier versions list them in the Standard edition.

```
vivado -mode batch -source boards/alinx_axku3/build.tcl -tclargs configs/lenia_orbium.json        # core AXI side at 250 MHz
vivado -mode batch -source boards/alinx_axku3/build.tcl -tclargs configs/lenia_orbium.json 125    # own 125 MHz AXI clock
```

The outputs land in `build/alinx_axku3/`, or in the directory given as a third argument (relative to the repository root), which keeps a build of the other clocking option apart: the Vivado project, `timing.rpt`, `utilization.rpt` and the flash image `ca_axku3.mcs`; the bitstream is `vivado/ca_axku3.runs/impl_1/ca_axku3_bd_wrapper.bit`. The host must use the configuration the bitstream was built with.

With Vivado 2026.2, `configs/lenia_orbium.json` and the core's AXI side on the XDMA user clock (the first command), the build takes about 15 minutes, ends without critical warnings, and meets every timing constraint; the XDMA's 250 MHz user clock has the least slack. Vivado places the eight PCIe lanes on the user guide's pins (lane 0 on P2/R5 to lane 7 on AF2/AF7), and `build.tcl` stops if the XDMA does not take the GT quad. The second clocking option has not been built in Vivado. The routed design uses:

| Resource | Used | Available | Of which the CA core |
|---|---|---|---|
| LUTs | 50,655 (31%) | 162,720 | 12,367 |
| Flip-flops | 69,787 (21%) | 325,440 | 21,515 |
| Block RAM (RAMB36) | 187.5 (52%) | 360 | 120 (line buffer 112) |
| DSP slices | 74 (5%) | 1,368 | 71 |

## Programming and first boot

* **Power**: the card can take its 12 V from the slot or from the adapter.
* **JTAG**: the 10-pin header needs a Xilinx-compatible cable (AMD Platform Cable USB II, Digilent JTAG-HS2 or HS3, or the ALINX downloader).
* **Boot from flash**: the host enumerates PCIe devices shortly after power-up, so the FPGA must be configured by then. In the Vivado Hardware Manager, add the configuration memory `mt25qu256-spi-x1_x2_x4`, program `ca_axku3.mcs`, and power-cycle the PC. The bitstream is compressed and loads over SPI x4 to keep configuration short; a faster configuration clock (`BITSTREAM.CONFIG.CONFIGRATE` in `axku3.xdc`) or dual quad SPI shortens it further. After a JTAG download alone, a warm reboot of the PC lets the host enumerate it, provided the card keeps its power, that is, with the adapter connected.

## Host

Build and load the XDMA driver from Xilinx `dma_ip_drivers`. `lspci -d 10ee:` should show the card (device ID 9038, the XDMA default for Gen3 x8), and the driver creates `/dev/xdma0_user` (registers), `/dev/xdma0_h2c_0` and `/dev/xdma0_c2h_0` (DMA to and from the DDR4). Then run the configuration the bitstream was built with:

```
PYTHONPATH=host:model python3 -m ca_host.cli --transport xdma --device /dev/xdma0 --config configs/lenia_orbium.json
PYTHONPATH=host:model python3 -m ca_host.cli --transport xdma --device /dev/xdma0 --config configs/lenia_orbium.json --frames 10 --headless --out frames
```

## When the board arrives

1. **Compare with ALINX's demo projects** (PCIe/XDMA and DDR4) and update `build.tcl` and `axku3.xdc` where they differ:
   * the DDR4 reference clock's I/O standard (`DIFF_SSTL12` here) and termination: the user guide's schematic shows the oscillator AC-coupled into bank 66 without an external termination resistor, and gives no I/O standard;
   * the DDR4 IP settings (memory part, here the -075 bin of the board's device, data rate, CAS latency, reference clock);
   * the configuration mode (SPIx4 here, or SPIx8 with both flashes) and rate;
   * PERST#'s pull-up (enabled here).
2. **Build.** The script builds in Vivado 2026.2; IP property names can change between versions, and a failing `set_property` names the property to fix.
3. **Standalone test** (12 V adapter, no PC): program over JTAG; LED1 should light (DDR4 calibrated).
4. **In the PC**: program the flash, install the card in a x8 or wider slot, and boot. LED2 should light, and `sudo lspci -vv -d 10ee:` should report `LnkSta: Speed 8GT/s, Width x8`.
5. **Run** the host CLI and look at the first frames.
6. **Timing**: if `timing.rpt` shows negative slack on the XDMA user clock, rebuild with `core_aclk_mhz` 125.
