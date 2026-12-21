# How the host can switch cores without losing the PCIe link

Research for issue #3, part of map #1. Researched 2026-12-21.

**Question:** Loading a new **core** means reconfiguring the FPGA, and a full reconfiguration drops the PCIe endpoint. What options do the candidate parts offer? The candidates are CertusPro-NX first, with Artix-7, Artix UltraScale+ and Efinix Titanium for comparison. And what config-flash size and interface does each option need?

Tags used below: **[verified]** means a primary source was read and is cited. **[derived]** means arithmetic or inference from cited facts. **[unverified]** means not confirmed from a primary source.

## TL;DR

- **CertusPro-NX has no partial reconfiguration**, so it cannot keep the link up while a core changes. The workable option is a full reconfiguration from a multiboot flash slot, a planned link drop, and a host-side remove and rescan. Config time is "less than 30 ms full device" for LFCPNX-100, which meets the power-up 100 ms rule easily.
- The **only candidate that keeps the link up** across a core swap is **Artix UltraScale+ (AU10P/AU15P/AU20P/AU25P)**. It does this with *Tandem PCIe with Field Updates*: the PCIe block is the static region, the core sits in a DFX partition, and the host loads the partial bitstream over PCIe through MCAP. AU7P is excluded.
- **Artix-7** supports Tandem and DFX, but its PCIe block **tops out at Gen2**, so it fails the Gen3 requirement.
- **Efinix Titanium** has no documented partial reconfiguration. It has internal reconfiguration to one of 4 flash images, so it is in the same position as CertusPro-NX: full reconfig plus rescan.
- **Recommendation for the board spec (CertusPro-NX):** use a single **QSPI NOR of at least 128 Mb, 256 Mb preferred**, on the Master SPI pins in x4 mode. Keep the MSPI port persistent in user mode so the PCIe shell can write core images into flash slots. Core switching then becomes "write slot, trigger MULTIBOOT/REFRESH, host remove and rescan". Expect a sub-second gap, with the link dropped.

## 1. The PCIe timing constraints that matter

- **Power-up / PERST# rule.** PG213 quotes the PCIe spec: "PERST# must deassert 100 ms after the power good of the systems has occurred" and "a PCI Express port must be ready to link train no more than 20 ms after PERST# has deasserted." [verified] <https://docs.amd.com/r/en-US/pg213-pcie4-ultrascale-plus/Tandem-Configuration>
- The Linux kernel cites PCIe CEM r5.1 §2.9.2 T_PVPERL = 100 ms (`PCIE_T_PVPERL_MS`). It also cites PCIe r6.0 §6.6.1: "Following exit from Conventional Reset, devices must be ready within 1 sec." Devices may extend that with Request Retry Status completions, and Linux polls for up to 60 s. [verified] <https://github.com/torvalds/linux/blob/master/drivers/pci/pci.h>, <https://github.com/torvalds/linux/blob/master/drivers/pci/pci.c>
- **What this means for core switching** [derived]: the 100 ms / 20 ms budget applies to cold boot and PERST#, when the BIOS enumerates the card. A mid-session core switch is a different problem. Any full reconfiguration takes the endpoint off the link, whatever the config speed. The host then has to treat it as a hot-remove followed by a re-add. Fast config only shortens the gap.

## 2. Options

### Option A: Full reconfiguration plus host remove/rescan (the link drops)

The host tells the shell which image to boot. The FPGA reconfigures from a flash slot, the link goes down and retrains, and the host re-enumerates.

Linux host side [verified, kernel ABI doc <https://github.com/torvalds/linux/blob/master/Documentation/ABI/testing/sysfs-bus-pci>]:
- `/sys/bus/pci/devices/<BDF>/remove`: "hot-remove the PCI device and any of its children".
- `/sys/bus/pci/devices/<bridge>/rescan` or `/sys/bus/pci/rescan`: "force a rescan ... and re-discover devices removed earlier".
- `/sys/bus/pci/devices/<BDF>/reset` and `reset_method` give a function-level or bus reset, where supported.

Suggested sequence [derived]:
1. Driver quiesces DMA and unbinds.
2. `remove` the endpoint.
3. Write the target slot to a shell register. The shell triggers MULTIBOOT/REFRESH.
4. Wait at least 100 ms after config DONE.
5. `rescan` the root port.
6. Rebind the driver.

The kernel FPGA-manager/fpga-region framework covers "which bridges to disable before programming and enable afterwards". It is a possible model for the driver, but it is aimed at Device Tree platforms. [verified] <https://github.com/torvalds/linux/blob/master/Documentation/driver-api/fpga/fpga-region.rst>

**Caveats** [unverified, test on target motherboards]:
- An unannounced link-down on a non-hotplug-capable root port can raise AER fatal errors or trigger DPC.
- On some firmware-first platforms it can cause an NMI or a machine check.
- Some root ports may need a secondary bus reset before they retrain.
- Removing the device *before* triggering the reconfig is the mitigation.
- The PCIe vendor/device ID and BAR layout must stay the same across all cores, so one driver can rebind (this feeds the "card identity" item in map #1).

Supported by: **every candidate** (CertusPro-NX, Artix-7, Artix US+, Titanium).

### Option B: Partial reconfiguration with a static PCIe shell (the link stays up)

The PCIe hard block and the DMA shell are static. The core lives in a reconfigurable partition, and the host streams the partial bitstream over PCIe.

- **Artix UltraScale+:** "Tandem (PCIe) with Field Updates is a predefined design structure that combines Tandem and DFX in a single design". "Tandem PCIe must be used for Field Updates", and "Tandem PROM does not support Field Updates". [verified] <https://docs.amd.com/r/en-US/pg213-pcie4-ultrascale-plus/Tandem-Configuration>
- PG213 (v1.3, 2026-12-09) *Supported Devices* lists PCIE40E4_X0Y0 support. Tandem Configuration: AU7P, AU10P, AU15P, AU20P, AU25P are all Production. Tandem PCIe with Field Updates: AU10P/15P/20P/25P are Production, and **AU7P is Not supported**. [verified] <https://docs.amd.com/r/en-US/pg213-pcie4-ultrascale-plus/Supported-Devices>
- UltraScale+ also supports "Reconfigurable Stage Twos". The stage-2 bitstreams are built with DFX, where "the PCIe IP is the static design and everything else is placed within a Reconfigurable Partition". [verified] <https://docs.amd.com/r/en-US/pg213-pcie4-ultrascale-plus/Reconfigurable-Stage-Twos>
- **Artix-7:** DFX supports xc7a15t/35t/50t/75t/100t/200t. It does not support A12T, A25T or Spartan-7. [verified] <https://docs.amd.com/r/2024.2-English/ug909-vivado-partial-reconfiguration/Supported-Devices>. DFX is technically possible, but the PCIe Gen3 requirement rules the family out (see §3).
- **CertusPro-NX:** no partial reconfiguration is documented. The sysCONFIG User Guide (FPGA-TN-02099 v3.2) and the configuration FAQ (FPGA-AN-02048 v1.4) describe only full-device configuration, dual/ping-pong/multi-boot, and Early I/O Release. Neither mentions "partial". [verified by full-text search of both documents] <https://www.frontgrade.com/sites/default/files/documents/fpga-tn-02099-3-2-sysconfig-user-guide-for-nexus-platform.pdf>, <https://frontgrade.com/sites/default/files/documents/fpga-an-02048-1-4-common-programming-configuration-faqs-crosslink-nx-certus-nx-certuspro-nx.pdf>. **Not supported.** No explicit "not supported" statement from Lattice was found.
- **Efinix Titanium:** no partial reconfiguration is documented in AN 033 (Configuring Titanium FPGAs v3.1) or AN 010 (Internal Reconfiguration v2.5). Their full-text search finds only full-image reconfiguration. [verified absence in those documents] **Not supported.**

### Option C: Tandem / fast config to meet the 100 ms boot rule

This handles cold boot only. It does not keep the link up across a core switch.

- **Artix US+ Tandem PROM:** "Load the single two-stage bitstream from the flash". **Tandem PCIe:** "Load the first stage bitstream from flash, and deliver the second stage bitstream over the PCIe link to the MCAP." [verified] PG213 Tandem Configuration (link above).
- **Artix-7 Tandem:** PG054 v3.3 (2024-12-06) Tandem supported devices list XC7A75T, XC7A100T and XC7A200T as Production. [verified] <https://docs.amd.com/r/en-US/pg054-7series-pcie/Supported-Devices>
- **CertusPro-NX** does not need Tandem. Lattice states "Less than 30 ms full device configuration for LFCPNX-100" and "I/O configures in 4 ms". [verified] Preliminary data sheet FPGA-DS-02086-0.81 (third-party mirror <https://static.chipdip.ru/lib/724/DOC030724073.pdf>) and <https://www.latticesemi.com/Products/FPGAandCPLD/CertusPro-NX>. Early I/O Release can drive left/right-bank I/O at the head of the bitstream. It is not supported with ECDSA authentication. [verified] FPGA-AN-02048 §3.1.6.
  - Cross-check [derived]: the worst-case 22.333 Mb uncompressed bitstream over x4 SPI at 150 MHz (600 Mb/s) takes about 37 ms. MCLK starts at 3.5 MHz for the header (TN-02099). The real number may be somewhat above 30 ms uncompressed, but it stays well inside 100 ms either way.
- **Efinix Titanium:** the PCIe controller "is ready for link training in 100 ms" after power-on reset, and reaches L0 within 100 ms of PERST# release. The note adds: "In some modes the FPGA enters user mode before the PCIe link up". [verified] Titanium PCIe Controller UG v1.8 *Link Up* <https://www.efinixinc.com/docs/titanium-pcie-ug-v1.8.pdf>. Config time = bitstream size ÷ (clock × bus width). x8 (two quad flashes) is supported. [verified] AN 033 <https://www.efinixinc.com/docs/an033-configuring-titanium-fpgas-v3.1.pdf>

### Option D: Fixed PCIe shell that soft-swaps cores without reconfiguring

On a part without PR, keeping PCIe alive while the core changes leaves two choices:
1. Put several cores in one bitstream and mux them. This is impractical at the Amiga AGA + 68020 size target. [derived]
2. Move PCIe to a separate device (a bridge chip or a second small FPGA) and reconfigure the main FPGA behind it. This adds BOM, board area and a chip-to-chip link. [derived; no vendor reference design found]

No candidate offers this natively beyond Option B.

## 3. Family matrix

| Family | PCIe hard block | Partial reconfig (Option B) | Tandem / fast boot (Option C) | Multi-image self-reconfig (Option A) | Config flash interface |
|---|---|---|---|---|---|
| CertusPro-NX (LFCPNX-50/100) | Gen3 x4, 1 block [verified, DS-02086 / product page] | **No** (not documented) | Not needed: < 30 ms full config | Dual, ping-pong, multi-boot: 2–5 patterns + golden (6th) [verified, AN-02048 §3.1.10–12]; MULTIBOOT primitive switches dynamically [verified, <https://www.latticesemi.com/products/designsoftwareandip/intellectualproperty/referencedesigns/referencedesigns05/multi-boot-reference-design>]; REFRESH via any active config port [verified, AN-02048 §3.1.8] | Master SPI x1/x2/x4 up to 150 MHz; **no octal** [verified, DS-02086 §2.15, TN-02099 §2]; Slave SPI from a host also possible |
| Artix-7 (7A75T/100T/200T) | **Gen1/Gen2 only, x1–x4; "does not support Gen3"** [verified, <https://docs.amd.com/r/en-US/pg054-7series-pcie/Minimum-Device-Requirements>] | Yes (DFX) | Tandem PROM/PCIe: 7A75T/100T/200T | MultiBoot/IPROG [unverified here; see UG470] | SPI x1/x2/x4, BPI [unverified here; see UG470] |
| Artix UltraScale+ (AU10P–AU25P) | PCIE40E4 (Gen3 x4 OK) [verified, PG213 table] | **Yes, Tandem PCIe + Field Updates** (not AU7P) | Tandem PROM / Tandem PCIe | MultiBoot [unverified here; see UG570] | SPI x1/x2/x4/dual-quad x8 [unverified here; see UG570] |
| Efinix Titanium (transceiver parts, e.g. Ti375) | Gen4 x4 controller (EP/RP), with link-down/hot-reset handling documented [verified, Titanium PCIe UG v1.8]. Which Titanium parts carry it was not verified here. | **No** (not documented) | Link-up ≤ 100 ms per UG | Internal reconfig, CBSEL[1:0] selects 1 of 4 images; golden fallback after 6 failed tries [verified, AN 010 / AN 033] | SPI x1/x4, x8 with two flashes [verified, AN 033] |

## 4. Config-flash size implications

| Part | Full bitstream (max) | Vendor flash recommendation | Notes |
|---|---|---|---|
| LFCPNX-100 | 22.333 Mb (MAX LRAM + MAX EBR, uncompressed) | 32 Mb single, **64 Mb dual-boot** | TN-02099 Table 4.1 [verified]. Flash up to 4 Gbit addressable with CR1 bits [verified, TN-02099 note 2]. |
| LFCPNX-50 | 18.122 Mb | 32 Mb / 64 Mb dual-boot | Same table [verified]. |
| XC7A100T / XC7A200T | 30,606,304 / 77,845,216 bits | min 32 / 128 Mb | UG470 Table 1-1 (v1.10 copy <https://eng.auburn.edu/~nelson/courses/elec4200/FPGA/ug470_7Series_Config.pdf>) [verified] |
| AU10P/AU15P, AU20P/AU25P | 42,799,456 / 123,449,056 bits | min 64 / 128 Mb | UG570 r1.20.1 Table 1 <https://docs.amd.com/r/en-US/ug570-ultrascale-configuration/Device-Resources-and-Configuration-Bitstream-Lengths> [verified] |
| Ti180 / Ti375 | 50.1 Mb / 106.0 Mb max; ~50 % when compressed | 4 images: Ti180 100 Mb compressed, Ti375 256 Mb compressed | AN 033 Tables 1–2 [verified] |

What each option needs from the flash [derived]:
- **Option A, cores cached in flash (CertusPro-NX):** golden + shell/menu image + N core slots, each about 22.3 Mb worst case. Multi-boot caps it at 5 + golden = 6 patterns, about 134 Mb, so a **256 Mb QSPI** fits the full 6-pattern set. **128 Mb** fits golden + 4 slots. The host can also rewrite one "current core" slot on every switch. That needs only **64 Mb** (Lattice's dual-boot recommendation), but it costs a flash erase/program on each switch: roughly 0.5–1 s extra, plus NOR wear. A typical NOR endurance of about 100k cycles is a generic figure [unverified for a specific part].
- For the shell to write flash, the MSPI pins must stay attached in user mode (`MASTER_SPI_PORT = QUAD`) [verified, AN-02048 §3.1.13].
- **Option B (Artix US+ Tandem PCIe + Field Updates):** flash holds only stage 1 (or stage 1 + an initial stage 2). Cores come from the host over PCIe/MCAP, so the flash holds no cores. The minimum flash for the part (64 Mb for AU10P/15P) is enough.
- No candidate needs **octal** flash. CertusPro-NX cannot use it, since its Master SPI is x1/x2/x4 only [verified].

## 5. Recommendation

1. **If CertusPro-NX stays the part (default):** accept that the link drops on a core switch. Design for **Option A**:
   - Fit one **256 Mb (or at least 128 Mb) 3.3 V/1.8 V QSPI NOR** on the Master SPI pins, wired for x4.
   - Set `MASTER_SPI_PORT = QUAD` so the shell can program slots.
   - Use the MULTIBOOT primitive or REFRESH to jump.
   - Route PERST# and PROGRAMN to the FPGA, and add JTAG for recovery (bring-up item on map #1).
   - The host driver does remove → trigger → wait → rescan. Keep vendor/device ID and BAR0 layout fixed across cores.
   - Emulated time never crosses the host (map #1), so a sub-second gap is acceptable.
2. **If a seamless core swap with the link up is a hard requirement:** the only verified candidate is **Artix UltraScale+ AU10P/AU15P** with Tandem PCIe + Field Updates. This moves away from the Lattice cost preference and needs Vivado DFX, so it should be a separate decision.
3. **Drop Artix-7** for this board: Gen2 maximum.

## 6. Open / unverified

- Host-platform behaviour on an unannounced link-down (AER/DPC/firmware-first) on typical consumer motherboards. Needs a bench test.
- Whether the Lattice PCIe IP (FPGA-IPUG for the CertusPro-NX PCIe core) documents a clean link-down / re-train path after REFRESH. The IP user guide was not read.
- The CertusPro-NX data sheet figures above come from preliminary DS-02086 v0.81 (2021) via a third-party mirror. Check them against the current Lattice release.
- 7-series and UltraScale+ multiboot and SPI-width details were not re-read for this note (UG470 / UG570).
- Which Efinix Titanium parts carry the PCIe hard controller (likely the transceiver parts such as Ti375). Check the per-part data sheet.
