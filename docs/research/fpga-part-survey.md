# FPGA part survey: PCIe Gen3 x4 + DDR + Amiga AGA core

Resolves ticket #2 on map #1. Researched 2026-12-21.

**Question.** Which FPGA families and parts give a PCIe Gen3 x4 endpoint, a hard DDR memory controller, and enough room for an Amiga AGA + 68020 core? The survey covers Lattice CertusPro-NX and Avant, AMD Artix-7 and Artix UltraScale+, and Efinix Titanium.

**Legend.** ✅ = read in a primary source during this research. ⚠️ = not verified: from a secondary or aggregator source, or from memory. Treat ⚠️ figures as placeholders until someone checks them.

## Answer in brief

1. **Only Efinix Titanium has a truly hard DDR controller.** Lattice (CertusPro-NX, Avant) and AMD (Artix-7, Artix US+) harden only the DDR PHY/I/O. The controller itself is soft IP in fabric. If "hard controller" is a firm requirement, only Efinix qualifies. If "hardened PHY + vendor controller IP" is acceptable, all except Artix-7 qualify.
2. **Toolchain cost reverses the "Lattice for cost" assumption.** Lattice's free Radiant licence produces only time-limited evaluation bitstreams for CertusPro-NX and Avant. A paid subscription is required (Mouser: about $3,061/yr node-locked ⚠️). Efinity is free for every Efinix device. Vivado Standard is free for AU7P–AU25P and Artix-7.
3. **The Amiga AGA + 68020 core is small.** It fits a 24.6k-LE Cyclone III (the MiST board). A 4-LUT-equivalent budget of about 25k for the core and about 40–45k with the PCIe/DDR/video shell is a reasonable estimate. Every candidate except LFCPNX-50 has 2× or more headroom.
4. **Ranking** (detail below):
   1. **Efinix Ti85 (N676, 0.8 mm) or Ti135**: hard PCIe Gen4 x4 (runs Gen3), hard LPDDR4/4x controller, free tools, 3.3 V HVIO, about $100 ⚠️.
   2. **Lattice LFCPNX-100 (BBG484, 0.8 mm)**: hard PCIe Gen3 x4 link layer, soft DDR3/LPDDR4 controller, about $110–160 ⚠️, plus a Radiant subscription.
   3. **AMD Artix US+ AU10P/AU15P (SBVB484)**: hard PCIe Gen3, soft DDR4 MIG, free Vivado, about $180+ ⚠️, 40-week lead time reported ⚠️.
   4. **Lattice Avant-G**: fits, but it is oversized and expensive (about $300+ ⚠️), and it needs a subscription.
   - **Ruled out:** Artix-7 (PCIe hard block is Gen2 only ⚠️). Avant-E (no SerDes/PCIe listed on its product page ✅). LFCPNX-50 (too tight once the shell is added; estimate).

## Candidate table

| | Efinix Ti85 | Efinix Ti135 | Lattice LFCPNX-100 | Lattice LFCPNX-50 | AMD AU15P | Lattice Avant-G30 |
|---|---|---|---|---|---|---|
| Logic | 83,232 LE ✅ | 132,192 LE ✅ | 96k LC ✅ | 52k LC ✅ | 170k SLC ⚠️ | 262k SLC / 163k LUT ✅ |
| Embedded RAM | 6.18 Mb ✅ | 9.83 Mb ✅ | 3,744 Kb EBR + 3,584 Kb LRAM ✅ | 1,728 Kb EBR + 2,048 Kb LRAM ✅ | ~5.3 Mb ⚠️ | 14.4 Mb ✅ |
| DSP | 300 ✅ | 480 ✅ | 156 (18×18) ✅ | 96 ✅ | ⚠️ | ⚠️ |
| PLLs | 9 (8 in N484) ✅ | 9 (8 in N484) ✅ | 4 ✅ | 3 ✅ | ⚠️ | ⚠️ |
| Hard PCIe | Gen4 x4, EP/RP, also 3.0/2.1/1.1 ✅ | Gen4 x4 ✅ (some Efinix tables say 2×4 ⚠️) | Gen3 x4 hard link layer ✅ | Gen3 x4 ✅ | Gen3 (Gen4 only in FFVB676) ⚠️ | Gen3 x8, hard link layer ✅ |
| PCIe IP cost | none found; hard block set up in Efinity Interface Designer (inference) | same | bundled with Radiant subscription from 2025.2 ✅ | same | Integrated block in Vivado ⚠️ | subscription ✅ |
| DDR | **hard** LPDDR4/4x ctrl + PHY, x16/x32, PHY up to 3,300 Mbps ✅ | same ✅ | soft controller; hardened DQS/gearing on bottom HP banks; DDR3/3L, LPDDR2/3/4, 1066 Mbps ✅ | same ✅ | soft MIG, DDR4 ⚠️ | hardened MEMPHY + soft controller, DDR4/LPDDR4 ✅ (WP) |
| 3.3 V I/O | HVIO 1.8/2.5/3.3 V ✅ | same ✅ | Wide Range banks up to 3.3 V ✅ | same ✅ | HD banks 3.3 V ⚠️ | LVCMOS 0.9–3.3 V ✅ (WP) |
| TMDS/HDMI | no TMDS standard listed ✅ | same | none listed (LVDS/SubLVDS on HP banks) ✅ | same | TMDS_33 in HD banks ⚠️ | not stated |
| Assembly-friendly package | N676 22×22 0.8 mm (84 HVIO / 139 HSIO) ✅; N484 pitch ambiguous ⚠️ | N676 0.8 mm ✅; N576 16×16 0.65 mm ✅ | BBG484 19×19 0.8 mm, 305 I/O, 8 SerDes ✅; BFG484 23×23 1.0 mm ✅ | BBG484 0.8 mm, 269 I/O ✅ | SBVB484 0.8 mm, 204 I/O ⚠️ | FBG644 19×23 ✅ |
| Price (qty 1) | ~$102.52 (TI85N576C3, 334 in stock at one distributor) ⚠️; ~€107 (TI85N484C4, DigiKey, not stocked) ⚠️ | not found ⚠️ | ~$111–118 (9BBG484C, Findchips) ⚠️; $160.42 (7BBG484C, Mouser) ⚠️; DigiKey lead time 16 wk ⚠️ | ~$76–85 (BFG484/8BBG484 variants) ⚠️ | ~$179 (Octopart) ⚠️; DigiKey 22–40 wk lead ⚠️ | ~$311–410 (E30-2CBG484I; Avant-G not found) ⚠️ |
| Toolchain | Efinity: free, all devices ✅ | same ✅ | Radiant subscription required ✅; ~$3,061/yr node-locked ⚠️ | same | Vivado Standard (free) lists AU7P–AU25P ⚠️ | subscription; "contact support" ✅ |

Other parts checked:

- **Avant-E (E30/E50/E70).** 262k–637k SLC, 1866 Mbps LPDDR4/DDR4 ✅. The product page lists no SerDes or PCIe ✅. It is unusable for a PCIe card.
- **Artix-7.** Hard PCIe block is Gen2 x4, GTP up to 6.6 Gb/s, and DDR3 is soft MIG ⚠️ (from memory of DS180; the AMD site did not answer during this research). It fails the Gen3 requirement.
- **Efinix Ti180/Ti90/Ti120.** Hard LPDDR4 but **no transceivers or PCIe** ✅. Ruled out.

## Amiga AGA + 68020 resource estimate

No published fit report for MiSTer Minimig-AGA was found. The estimate below rests on these data points:

- **MiST board.** Altera Cyclone III **EP3C25** with 32 MB SDRAM ([amigastore.eu listing](https://amigastore.eu/en/318-mist-fpga-computer.html), ⚠️ retailer). EP3C16 is "not large enough to hold the Minimig design" ([retroramblings.net](https://retroramblings.net/?p=218), ⚠️ blog). EP3C25 = 24,624 LEs ⚠️ (Altera spec, from memory). MiST runs Minimig-AGA with a 68020 (TG68K) ([MiST wiki](https://github.com/mist-devel/mist-board/wiki)).
- **MiSTer Minimig-AGA.** 68000/010/EC020/EC030/030, AGA, RTG with Picasso96, built on TG68K.C ([repo README](https://github.com/MiSTer-devel/Minimig-AGA_MiSTer)) ✅. RTG, the 030 and the blitter make it larger than the MiST build. Size unknown.
- **Analogue Pocket port.** Runs AGA + 68020 on a Cyclone V 5CEBA4 ([analogue-amiga](https://github.com/rsn8887/analogue-amiga)). The device size (~49k LE) is ⚠️.

Estimate in 4-LUT-equivalents (assumption: 1 Lattice LC ≈ 1 Efinix LE ≈ 1 Altera LE; this is ⚠️, since Efinix XLR cells are not strictly 4-LUTs):

| Block | Estimate |
|---|---|
| Minimig-AGA + TG68K 68020, no RTG | ≤ 25k (bounded by EP3C25 fit) |
| Soft DDR3/LPDDR4 controller (Lattice/AMD only) | ~5–8k ⚠️ |
| PCIe glue/DMA above the hard link layer | ~5–10k ⚠️ |
| Video out (15 kHz RGB + HDMI timing), audio, host mailbox | ~2–4k ⚠️ |
| **Total** | **~35–45k** |

Fit: Ti85 at ~45–55%, Ti135 at ~30%, LFCPNX-100 at ~40–45%, LFCPNX-50 at ~70–85% (too tight for P&R headroom and future cores), AU15P with lots of room. Block RAM is not a constraint: AGA palette and sprite/bitplane buffers are well under 1 Mb ⚠️. Every candidate has ≥ 3.7 Mb.

**Firm this up** with one Quartus compile of Minimig-AGA_MiSTer for the DE10-Nano. Read "Logic utilization (in ALMs)" from `*.fit.rpt` and subtract the `sys/` framework.

## Recommendation

Choose **Efinix Titanium Ti85N676** as the primary part (upgrade path: Ti135N676, same footprint family ⚠️ pin-compatibility unverified). Reasons:

- It is the only surveyed family with a genuinely **hard** DDR controller.
- Hard PCIe Gen4 x4 covers the Gen3 x4 requirement.
- The toolchain is free. Lattice needs about $3k/yr.
- It has 3.3 V HVIO for analog RGB DAC/joystick logic.
- The 0.8 mm 22×22 BGA suits JLCPCB/PCBWay-class assembly.

The trade-off: memory must be LPDDR4/4x (x16 or x32), whose routing is harder than DDR3. The smallest LPDDR4 parts are far over the 8 MB minimum, which is not a problem.

Keep **LFCPNX-100-xBBG484** as the fallback if the map holds to "Lattice preferred". It is cheaper silicon and supports DDR3L. Budget for the Radiant subscription.

## Open caveats

- **Map conflict.** Map #1 says "Lattice preferred for cost". With subscription-only Radiant for CertusPro-NX, that premise no longer holds for a hobby run. This needs a decision.
- **"Hard DDR controller" wording.** Lattice and AMD offer only hardened PHY + soft controller. The map should state whether that is acceptable.
- **HDMI.** No candidate's primary docs list a TMDS I/O standard (AMD's TMDS_33 is ⚠️). Plan for an external HDMI transmitter (it also carries HDMI audio) or an AC-coupled/level-shifted LVDS/SerDes scheme. This belongs to the video-output ticket.
- **Prices and stock** come from aggregator snippets and regional DigiKey pages, not live US distributor pages: DigiKey/Mouser search pages did not render, and Mouser/AMD sites timed out. Re-check before locking.
- **Efinix PCIe licence.** No licence term appears in the Titanium PCIe UG. "Free" is an inference from Efinity being free and the controller being a hard block. Confirm with Efinix.
- **Ti85N484 ball pitch** is ambiguous in the selector guide (0.65 mm 15×15 vs 0.8 mm 18×18). Check the Ti85 datasheet package drawing.
- **Artix-7 and Artix US+ figures** are mostly ⚠️: the AMD site did not answer during this research.

## Sources

Lattice:
- CertusPro-NX product page (logic, EBR/LRAM, PLL, SerDes, packages, pitch, I/O): https://www.latticesemi.com/Products/FPGAandCPLD/CertusPro-NX
- CertusPro-NX data sheet FPGA-DS-02086-0.81 (preliminary): Wide Range banks up to 3.3 V, HP banks ≤ 1.8 V for DDR/LVDS, hard PCIe link layer x1 + x4, Gen1/2/3, DQS grouping (sections 2.11, 2.20). Mirror: https://static.chipdip.ru/lib/724/DOC030724073.pdf (official current revision is 2.0; not fetched).
- LPDDR4 Memory Controller IP (HDL soft core; lists LFCPNX-50/-100): https://radiantip.latticesemi.com/IP_Repository/extract/latticesemi.com_memory_controller_2.7.0/doc/introduction.html
- DDR3 SDRAM Controller IP: https://www.latticesemi.com/Products/DesignSoftwareAndIP/IntellectualProperty/IPCore/IPCores01/DDR3SDRAMController
- Radiant licensing table (LFCPNX free = evaluation, time-limited bitstream): https://www.latticesemi.com/Products/DesignSoftwareAndIP/FPGAandLDS/Radiant
- Lattice licensing matrix (Radiant CertusPro-NX = SUBSCRIPTION): https://www.latticesemi.com/Support/Licensing
- Radiant version history (PCIe, DDR4, LPDDR4 IP bundled with subscription from 2025.2): https://www.latticesemi.com/Products/DesignSoftwareAndIP/FPGAandLDS/Radiant/RadiantVersionHistory
- Avant-E: https://www.latticesemi.com/Products/FPGAandCPLD/Avant-E
- Avant-G: https://www.latticesemi.com/Products/FPGAandCPLD/Avant-G
- Avant white paper (hardened MEMPHY + soft controller, GPIO 0.9–3.3 V): https://mouser.com/pdfDocs/WP0032_LatticeAvant_White_Paper_V1.pdf (seen via search snippet only)

Efinix:
- Titanium family page: https://www.efinixinc.com/products-titanium.html
- Titanium selector guide v3.3 (LE/RAM/DSP/PLL/HVIO/HSIO per package, package pitch table): https://www.efinixinc.com/docs/titanium-selector-guide-v3.3.pdf
- Ti85 features (HVIO 1.8/2.5/3.3 V, PCIe Gen4 x4 EP/RP, 9 PLLs, LPDDR4 x32): https://www.efinixinc.com/docs-html/dsti85/topics/ds-features-ti85.html
- DDR DRAM controller UG v2.9 (hardened controller + PHY, up to 3,300 Mbps, per-package widths): https://www.efinixinc.com/docs/ddr-dram-controller-ti-ug-v2.9.pdf
- Titanium PCIe controller UG v1.8: https://www.efinixinc.com/docs/titanium-pcie-ug-v1.8.pdf
- Efinity free licence: https://www.efinixinc.com/products-efinity.html

AMD (mostly ⚠️; the site did not answer during this research):
- Artix US+ product page: https://www.amd.com/en/products/adaptive-socs-and-fpgas/fpga/artix-ultrascale-plus.html
- PG213 supported devices (AU7P–AU25P PCIE40E4 block): https://docs.amd.com/r/en-US/pg213-pcie4-ultrascale-plus/Supported-Devices
- UG973 device availability by tier (Standard: XCAU7P/10P/15P/20P/25P): https://docs.amd.com/r/en-US/ug973-vivado-release-notes-install-license/Supported-Devices
- 7 Series overview DS180: https://docs.amd.com/v/u/en-US/ds180_7Series_Overview

Distributor/price snapshots (all ⚠️):
- LFCPNX-100-9BBG484C, DigiKey: https://digikey.cn/en/products/detail/lattice-semiconductor-corporation/LFCPNX-100-9BBG484C/18138670 and Findchips: https://www.findchips.com/search/pnx100.
- TI85N576C3, Octopart: https://octopart.com/part/efinix/TI85N576C3
- TI85N484C4, DigiKey: https://www.digikey.de/en/products/detail/efinix-inc/TI85N484C4/25318103
- XCAU15P-1SBVB484E, Octopart: https://octopart.com/part/amd/XCAU15P-1SBVB484E
- LAV-AT-E30-2CBG484I: https://www.electronicsdatasheets.com/manufacturers/lattice-semiconductor-corporation/parts/lav-at-e30-2cbg484i
- Radiant subscription (LSC-SW-RADIANT-NL), Mouser: https://www.mouser.com/c/embedded-solutions/engineering-tools/development-software/?pg=36
