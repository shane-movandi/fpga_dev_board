# Clock sources for the board

Research for issue #10 (map #1). Question: with the FPGA locked as the Efinix Titanium `TI135N676I3`, can its PLLs make exact PAL-derived clocks with jitter that suits the HDMI transmitter and the video DAC? If not, which external clock parts should the board carry? The note also covers PCIe reference-clock handling and the LPDDR4 PLL reference.

The note was researched on 2026-12-21. Efinix facts come from the Ti135 data sheet v1.9 (Sept 2026), Titanium Interfaces UG v8.0, Titanium PCIe Controller UG v1.8, AN 063 v1.3 and the Ti375 N1156 dev-kit UG v1.5. Clock-generator facts come from vendor data sheets. The arithmetic was done with exact rationals in Python, and the script is reproduced in the appendix. Anything marked **[unverified]** could not be confirmed from a primary source in this session. The ADI site (ADV7513/ADV7123 data sheets) timed out again, as it did for #5.

## Answer

**The Ti135 PLLs alone are good enough for a first board, but not "exact".** Add **one Si5351A clock generator (I2C, 25 MHz crystal)** for core, video and audio clocks, plus **one fixed 25 MHz oscillator** for the system PLLs. Take PCIe REFCLK straight from the slot.

1. **Ti135 PLL limits that matter** [ds Table 123/124]: FIN 16–800 MHz, FPFD 16–800 MHz, VCO 2.2–5.5 GHz, post-divided VCO ≤ 4 GHz. Period jitter is ≤ 200 ps p-p in integer mode and **≤ 650 ps p-p in fractional mode** (850 ps with a noisy input). FIN ≥ 16 MHz and FPFD ≥ 16 MHz together mean that **any reference ≤ 32 MHz must use N = 1**. The fine control therefore has to come from the output divider C (1–128) and from the feedback multiplier.
2. **Integer mode from a 25/50/100 MHz reference:** 27.000 MHz is exact. Amiga PAL 28.37516 MHz is at best **−17.8 ppm** (50 or 100 MHz reference) or −75.6 ppm (25 MHz). 12.288 MHz is +11.0 ppm and 11.2896 MHz is +64 ppm (table below). Every clock from one reference stays locked to every other, so nothing drifts. The absolute errors are about the size of a normal crystal's tolerance.
3. **Fractional mode** exists: CLKOUT1 becomes a fractional feedback divider driven by a delta-sigma modulator [ds p.72]. **Efinix does not publish its fraction resolution or the M/N counter ranges** for FPLL V1. It also costs one output (CLKOUT1) and roughly triples the specified period jitter. It cannot be used on the PLL that clocks DDR [ds p.54].
4. **Jitter is not the constraint for video.** 650 ps p-p is 1.8 % of a 27 MHz pixel (37.0 ns). ADI says the ADV7513 has no input-clock jitter spec as long as setup/hold is met [adi-ez]. A 15 kHz CRT's horizontal PLL is far noisier than that **[derived]**. Audio jitter matters more, and the PCM5102A asks for "low phase jitter" with no number [pcm §8.6].
5. **Why add the Si5351 anyway** (about $1, MSOP-10): from one 900 MHz integer VCO it makes **28.37516, 17.734475, 27.000, 12.288, 11.2896 and 3.072 MHz all exactly (0 ppm)**. Its fractional denominator goes to 1 048 575 and 28 375 160 = 2³·5·11·64489 fits [an619]. Its jitter is 70 ps p-p typical, 155 ps max [si5351 Table 6]. Each core reprograms it at boot over I2C, so cores whose clock families do not fit integer ratios of 25 MHz still get exact clocks. It can also make the **Amiga-line-locked HDMI clock 28.37516 × 216/227 = 27.000152 MHz** to within 10⁻¹⁴, which an integer FPGA PLL cannot do because 227 is prime. That clock lets the #5 line-resample path run with zero slip.
6. **PCIe:** use the **slot's 100 MHz HCSL REFCLK on `Q0_REFCLK0_P/N`** in the common-clock architecture. The transceiver accepts slot SSC (≤ 5000 ppm deviation, 30–33 kHz) [ds Table 132], so leave SRIS off. Efinix recommends a **temporary PHY clock from PLL BR0 or BR1** while the PHY configures, because the slot clock may not be valid yet. That PLL therefore needs a **local reference** on a BR0/BR1 `PLLIN` pin [pcie-ug p.72]. An optional 100 MHz HCSL oscillator on `Q0_REFCLK1` (DNP) gives a bench fallback, the same pattern as Efinix's Ti375 N1156 board [n1156 Table 1].
7. **LPDDR4:** CLKOUT3 of PLL **BL0, BL1 or BL2** clocks the DDR block at ¼ of the data rate. The reference must come from an **I/O pad**, in **integer mode** with no SSC and no programmable duty cycle [ds pp.50, 54]. The I3 speed grade caps LPDDR4 at **2.8 Gb/s, so CLKOUT3 = 700 MHz** [ds Table 103]. A 25 MHz oscillator gives this exactly (25 × 112 / 4).

### Recommended clock tree

| Source | Part (example) | Feeds | FPGA pin / PLL (N676) [ds Table 54] | Notes |
|---|---|---|---|---|
| PCIe slot REFCLK, 100 MHz HCSL | (edge fingers A13/A14) | Transceiver Q0 common PLL | `Q0_REFCLK0_P/N` | Common clock, SSC allowed, SRIS off. Terminate per AN 063 (see below). |
| 25 MHz oscillator #1 (LVCMOS, ±25–50 ppm) | any 3.3 V XO, e.g. 3225 can | DDR PLL | **BL0** REFCLK0 `GPIOB_P_00_PLLIN0` (HSIO, ≤ 1.8 V) or REFCLK1 `GPIOL_25_PLLIN1` | 700 MHz CLKOUT3 in integer mode. A free BL output can also make other system clocks. |
| 25 MHz oscillator #2, or a 1:2 buffer off #1 | same | PCIe temporary PHY clock + AXI 250 MHz + APB | **BR0** REFCLK1 `GPIOR_129_PLLIN1` (or BR1 `GPIOR_130_PLLIN1`) | Avoid `GPIOB_P_25_CDI3_PLLIN0` (BR1 REFCLK0), because CDI3 is an x4 SPI config data pin. |
| Si5351A-B-GT + 25 MHz crystal | Skyworks Si5351A (MSOP-10, 3 outputs) | CLK0 core/pixel base, CLK1 audio base, CLK2 HDMI or spare | **TL0** `GPIOL_72_PLLIN1`, **TR0** `GPIOR_78_PLLIN1`, **TR2** `GPIOR_86_PLLIN1` (single-ended PLLIN1 pins) | All outputs ≥ 16 MHz (the FPGA FIN floor). Programmed by the FPGA over I2C after configuration. Outputs stay off until then. |
| (DNP) 100 MHz LP-HCSL oscillator | e.g. Abracon AK3LP series (named in AN 063) | Q0 alternative refclk | `Q0_REFCLK1_P/N` | Bench and SRIS experiments only. |
| FPGA internal oscillator | on-die, 10/20/40/80 MHz, ±20 % [ds p.63] | SPI config clock only | — | Not usable for anything timed. |

PLL budget: BL0 (DDR), BR0 (PCIe temp/system), TL0 (core + pixel), TR0 (audio). That is 4 of 9. The other five stay spare, for example for a 2× pixel clock or a separate HDMI clock domain.

## Targets and why "exact" mostly means "one reference"

| Target | Exact value | Derivation |
|---|---|---|
| PAL colour subcarrier fsc | 4 433 618.75 Hz | 283.75 × 15 625 + 25 [ITU-R BT.470; not re-read here, standard value] |
| Amiga PAL master clock | **28 375 160 Hz** = 6.4 × fsc = 2³·5·11·64489 | 8 × the 3 546 895 Hz PAL system clock [hrm] |
| 4 × fsc (C64-family base) | 17 734 475 Hz = 5²·11·64489 | 4 × fsc |
| HDMI 288p/576p pixel clock | 27 000 000 Hz = 2⁶·3³·5⁶ | CEA-861 VIC 17/18/23/24 (#5) |
| Amiga-line-locked HDMI clock | 27 000 152.2467 Hz = 28.37516 MHz × 1728/1816 | Makes a 1728-clock HDMI line equal a 1816-clock Amiga line **[1816: unverified, from #5]** |
| Audio MCLK 48k / 44.1k family | 12 288 000 = 2¹⁵·3·5³ / 11 289 600 = 2¹⁰·3²·5²·7² | 256 fs |
| I2S BCK (64 fs @ 48 kHz) | 3 072 000 Hz | PCM5102A Table 11 (#6) |

Things that need exact or locked ratios:
- **Pixel clock to core clock.** The core drives the ADV7123 and ADV7513 in its own clock domain, so this ratio is exact by construction, whatever the reference.
- **Core to audio.** If both come from the same crystal, the audio FIFO never drifts. With separate crystals, a ±50 ppm pair slips one 48 kHz sample about every 0.2 s **[derived: 48 000 × 100 ppm = 4.8 samples/s]**, so the core would need a rate-matching resampler.
- **Absolute frequency.** This matters only against the outside world: TV line-rate tolerance, and the HDMI 27 MHz tolerance (± 0.5 % is commonly cited, **[unverified]**, spec not read). It would matter a lot for a future **composite/S-video** output, where a PAL decoder needs fsc within a few Hz **[unverified]**. A clock 18 ppm low is 80 Hz off fsc. If composite comes back (deferred in map #1), the Si5351 becomes mandatory and its crystal needs ≤ ±10 ppm.

Amiga line rate for reference: 3 546 895 / 227 = 15 625.088 Hz, and a 313-line field = 49.920 Hz. The 227 colour clocks per line figure is **[unverified]**. The HRM page that was read gives the 3 546 895 Hz clock and 312/313-line PAL fields but not the line length [hrm].

## Ti135 fractional PLL (FPLL V1): what is documented

Source: [ds pp.64–74, Tables 49, 54, 123, 124]; [intf pp.216–226].

- Structure: N pre-divider, M feedback multiplier, O post-divider and five output dividers C (CLKOUT0–4). A delta-sigma modulator provides the fractional mode. Up to four reference inputs, selectable live with CLKSEL (hold the PLL in reset while switching). Dynamic reconfiguration covers N, M, O, the delta-sigma modulator, C, phase, delay and inversion. Cascading is allowed, at most two PLLs deep.
- Equations: FPFD = FIN/N, FPLL = FPFD·M·CFBK, FVCO = FPLL·O, **FOUT = FIN·M·CFBK/(N·C)**.
- Limits (Table 123): FIN 16–800 MHz, FOUT 0.1342–1000 MHz, FVCO 2200–5500 MHz, FPLL ≤ 4000 MHz, FPFD 16–800 MHz.
- AC (Table 124, nominal voltage, room temperature): duty cycle 45–55 %. Period jitter p-p is 200 ps (with 20 ps input jitter) and 400 ps (with a noisy input up to 800 ps). **Fractional mode: 650 ps, or 850 ps with a noisy input.** Lock time 300 typ / 600 max PFD cycles. Input high/low ≥ 0.56 ns.
- Output divider C: 1–128 (Interface Designer rule `pll_rule_output_divider`) [intf p.213]. **M and N ranges and the fraction width are not published** for FPLL V1. The Interface Designer's manual-mode table (N 1,2,4; M 1,2,4; O 1–128 in powers of two) is for the older PLL V3 [intf Table 115]. The Dynamic Reconfiguration core UG gives no field widths either [pdr]. **Open question below.**
- Fractional mode rules: local feedback through CLKOUT1, so CLKOUT1 cannot clock logic. It cannot be combined with programmable duty cycle. SSC needs fractional mode. SSC is 30–33 kHz, ≤ 0.5 % amplitude, up/down/centre [ds p.73].
- The reference must come from a `PLLIN` I/O pad, which is required for DDR and recommended generally. Using the core clock tree "may induce additional jitter" [ds p.50].

### Achievable frequencies, integer mode

Method: N limited by FPFD ≥ 16 MHz. C searched over 1–128. K = M·CFBK taken as any integer subject to FPLL ≤ 4 GHz and FPLL·O ∈ [2.2, 5.5] GHz for some O ∈ {1, 2, 4, …, 128}. Because the M range is unpublished, **these are best cases**: a real M range could rule some of them out. The best K is small in every row (≤ 206), so this is unlikely.

| Reference → target | N | K | C | FPLL (MHz) | Output (Hz) | Error |
|---|---|---|---|---|---|---|
| 25 → 27.000 | 1 | 27 | 25 | 675 (O = 4 → VCO 2700) | 27 000 000 | **0** |
| 25 → 28.37516 | 1 | 143 | 126 | 3575 | 28 373 015.87 | **−75.6 ppm** |
| 50 → 28.37516 | 3 | 206 | 121 | 3433.33 | 28 374 655.65 | **−17.8 ppm** |
| 100 → 28.37516 | 3 | 103 | 121 | 3433.33 | 28 374 655.65 | −17.8 ppm |
| 25 → 17.734475 | 1 | 83 | 117 | 2075 | 17 735 042.74 | +32.0 ppm |
| 25 → 12.288 | 1 | 29 | 59 | 725 | 12 288 135.59 | +11.0 ppm |
| 25 → 11.2896 | 1 | 14 | 31 | 350 | 11 290 322.58 | +64.0 ppm |
| 27 → 12.288 | 1 | 56 | 123 | 1512 | 12 292 682.93 | +381 ppm |
| 17.734475 → 28.37516 | 1 | 8 | 5 | 141.88 (O = 16 → VCO 2270) | 28 375 160 | **0** |
| 17.734475 → 27.000 | 1 | 169 | 111 | 2997.13 | 27 001 137.61 | +42.1 ppm |
| 24.576 → 12.288 | 1 | 1 | 2 | — | 12 288 000 | 0 |
| 25 → 700 (DDR CLKOUT3) | 1 | 112 | 4 | 2800 | 700 000 000 | 0 |

Takeaways:
- No single fixed oscillator makes both the PAL family (factor 64489) and the 27 MHz/audio families exactly. A PAL-family oscillator (17.734475 or 28.37516 MHz, both ≥ 16 MHz) makes the Amiga clock exact but puts 27 MHz 42 ppm off.
- An exact 216/227 ratio between two outputs of one integer PLL needs C₁/C₂ = 227/216, and C ≤ 128 rules that out.

### Jitter budget versus the outputs

| Output | Clock | Requirement found | Margin with FPLL fractional (650 ps p-p) |
|---|---|---|---|
| ADV7513 input (27 MHz, 2× repeat internally) | pixel | Input clock ≤ 165 MHz; TMDS output 20–165 MHz. No input jitter spec: "no input clock jitter is defined or required, as long as the input timing constraints are met" (ADI engineer). The 0.25 Tbit HDMI limit applies to the TMDS output, not the input [adi-ez, adv-ds snippet] | 1.8 % of a 37 ns period. Setup/hold is adjustable in 400 ps steps [adv-ds snippet] |
| ADV7123 DAC | pixel | Not read (ADI site down) **[unverified]** | 650 ps against a ~35 ns pixel on a 64 µs line is invisible on a CRT **[derived]** |
| PCM5102A, BCK-PLL mode | BCK 3.072 MHz | "use a clock source with low phase jitter" with no number. Rate detect tolerates ±4 % [pcm §8.6, §9.3.5.2] | Prefer integer-mode or Si5351 audio clocks |
| ADV7513 audio | I2S | N/CTS is regenerated from the TMDS clock (#5). With 27 MHz and 48 kHz, N = 6144 gives an integer CTS of 27 000 **[derived: CTS = fTMDS·N/(128·fs)]** | Locking audio to the same reference as video keeps CTS constant |

## External clock-generator options

| Part | Architecture | Exact for all targets? | Jitter | Fit |
|---|---|---|---|---|
| **Si5351A-B-GT** (Skyworks) | 25/27 MHz crystal. 2 PLLs, 600–900 MHz VCO, feedback a+b/c (15–90, c ≤ 1 048 575). Per-output fractional Multisynth 8–2048 (or 4/6/8), R ÷1–128. 2.5 kHz–200 MHz. 3 outputs (MSOP-10) or 8 (QFN-20, Si5351C also takes CLKIN 10–100 MHz) [si5351, an619] | **Yes**: every target in the table is exact from one 900 MHz integer VCO (MS = 22 500 000/709 379 for 28.37516 MHz). The locked 27.000152 is within 10⁻¹⁴ | 70 ps typ / 155 ps max p-p period, all outputs running [si5351 Table 6] | **Recommended.** Cheap, I2C, widely used. Outputs are off at power-up unless a custom NVM part is ordered |
| CDCE913 (TI) | 1 PLL (VCO 80–230 MHz), M 1–511, N 1–4095, Pdiv 1–127. 3 LVCMOS outputs, EEPROM, SSC, crystal 8–32 MHz [cdce913] | No: one VCO, so all outputs are integer divisions of one VCO | 60 typ / 100 max ps p-p | Usable for a single family only |
| CDCE6214 (TI) | 1 frac-N PLL (VCO 2335–2615 MHz, 24-bit num/den), PSA/PSB ÷4/5/6, 14-bit integer output dividers. LP-HCSL/LVDS/LVCMOS, PCIe Gen1–4 with SSC [cdce6214] | No for mixed families (one VCO, integer output dividers) | 1.7 ps rms fractional | PCIe-grade. Overkill here, and the slot already supplies REFCLK |
| Si549 (Skyworks) | Single-output I2C any-frequency XO, 0.2–1500 MHz, < 1 ppb resolution [si549] | Yes, but one frequency per part | 95 fs rms | One part per clock, expensive **[price unverified]**. Overkill |
| Si5340/Si5341 (Skyworks) | Jitter-attenuating multi-output synthesiser **[not read]** | Yes | sub-ps | Overkill and costly for 27 MHz parallel video |
| Dedicated XOs (17.734475, 28.37516, 24.576, 22.5792 MHz) | Fixed | Exact only within their own family. Needs 3–4 cans and 3–4 PLL pins | XO-grade | Works, but loses per-core flexibility. Rejected in favour of the Si5351 |

## PCIe reference clock

- **Slot side:** the add-in card receives 100 MHz HCSL on edge pins A13/A14 [an063 Table 4 and note]. Frequency stability is ±300 ppm for Gen4 and below. The allowed average period accuracy is −300 to +2800 ppm, which includes SSC down-spread. The absolute period is 9.847–10.203 ns, cycle-to-cycle jitter ≤ 150 ps, and the phase-jitter limit for Gen3 is 1.0 ps rms [an063 Tables 5, 6]. The PCIe CEM spec itself was not read.
- **Ti135 side:** HCSL-compatible input. VID 0.4–0.8 V typ, VI 0–VDDA. **SSC deviation ≤ 5000 ppm at 30–33 kHz**. Phase-noise mask −80 dBc/Hz at 100 Hz down to −140 dBc/Hz at 1 MHz. Duty cycle 45–55 %. **Internal termination 40–62.5 Ω, off by default, including when unconfigured** [ds Table 132]. Absolute maximum on the REFCLK pins is −0.5 to 1.05 V [ds abs-max table]. The PCIe-mode common PLL accepts 99.97–100.03 MHz with SRIS disabled [ds Table 130].
- **Architecture:** common refclk (host and card share the slot clock). SSC is supported in both architectures [an063]. SRIS (separate refclk with independent SSC) is supported by the controller but optional. It widens tolerance from 600 to 5600 ppm and cannot be combined with ASPM [pcie-ug p.10]. **Leave SRIS off** and use the slot clock.
- **Termination:** for an HCSL source, AN 063 Fig. 2 says to disable internal termination and fit **50 Ω external termination** to ground on each leg [an063 Fig. 2]. Fig. 10 shows the CEM source with series Rs on the motherboard side. **Recommendation:** route A13/A14 as an 85–100 Ω differential pair, DC-coupled, to `Q0_REFCLK0_P/N`, with 2 × 49.9 Ω to GND placed at the FPGA balls and internal termination off. Check this against the Ti375 N1156 dev-board schematic before layout (open question).
- **Power-up:** "If you are using transceivers, the external reference clock must be ready before CRESET_N is released" [ds p.92]. The slot REFCLK is not guaranteed that early. Efinix's answer is the Interface Designer option "Reference clock from on-board crystal" set **off**, plus a **temporary PHY clock from PLL BR0 or BR1** (CLKOUT4 for Quad 0) in local-feedback mode. After the PHY configures, the reference reverts to the edge connector [pcie-ug p.72]. Hence the 25 MHz oscillator on a BR0/BR1 `PLLIN` pin. The frequency the temporary PLL must output is not stated (see open questions).
- **Prior art:** Efinix's Ti375 N1156 board routes the edge REFCLK to `Q0_REFCLK0` and a local 100 MHz oscillator to `Q0_REFCLK1` [n1156 Table 1 and edge pinout]. Switching REFCLK0 to REFCLK1 needs the clock toggling [an063 note].

## LPDDR4 reference clock

- DDR block clock = CLKOUT3 of PLL BL0, BL1 or BL2 (Interface Designer CLKIN 0/1/2), at ¼ of the PHY data rate [ds Table 34].
- The reference must come from a pad (not the clock tree). No programmable duty cycle, fractional output or SSC on that PLL [ds pp.50, 54]. Efinity flags fractional mode on a DDR PLL as an error [intf p.82, rule message "PLL {pll_inst_name} driving DDR should disable fractional mode"].
- `TI135N676I3` (I3 grade) is capped at **2.8 Gb/s, so CLKOUT3 = 700 MHz**. The C4/I4 grade allows 3.3 Gb/s [ds Table 103]. From 25 MHz: N = 1, K = 112, FPLL = 2800 MHz, C = 4. That is exact and integer.
- No external DDR clock part is needed. The LPDDR4 CK is generated by the hard PHY.

## Open questions (candidates for new tickets)

1. **FPLL V1 M/N ranges and fraction width.** These are unpublished. Generate a few PLLs in Efinity's Interface Designer (manual mode, Ti135N676) and note what the calculator accepts. Or ask Efinix support. This decides whether the Si5351 is optional or required.
2. **Frequency of the PCIe temporary PHY clock** on BR0/BR1 CLKOUT4, and whether its reference must be a particular frequency (25 vs 100 MHz). Check in Efinity's PCIe example design for Ti135 N676.
3. **Bank and voltage of each chosen `PLLIN` pin** in the Ti135 N676 pinout. GPIOB/GPIOT `_P_` pins are HSIO (≤ 1.98 V input). GPIOL/GPIOR `PLLIN1` pins are assumed to be HVIO corner banks **[unverified]**. The Si5351 VDDO (or the XO supply) must match. This links to the power-tree ticket.
4. **PCIe REFCLK termination on the add-in-card side.** Confirm DC-coupled 2 × 49.9 Ω at the receiver versus relying on the source, using the Ti375 N1156 dev-board schematic or Efinix support.
5. **Amiga line length** (227 CCK ⇒ 15 625.088 Hz, 1816 clocks at 28.37516 MHz). Confirm from the core RTL or Agnus documentation. It sets whether the HDMI path uses the locked 27.000152 MHz clock.
6. **Composite/S-video revival** (deferred in map #1). If it returns, fsc accuracy pushes the Si5351 crystal spec to ≤ ±10 ppm.
7. **Si5351 programming owner:** the FPGA (I2C master in every core's shell) or the host via the FPGA. It also needs a fallback "safe" frequency, e.g. a factory-NVM Si5351A-Bxxxxx part that starts at 27 MHz without I2C.

## Sources

- [ds] Efinix, *Ti135 Data Sheet* DSTi135-v1.9, Sept 2026: Features and Table 2 (p.4–6), DDR DRAM Interface (pp.48–55, Table 34), Oscillator (p.63), Fractional PLL (pp.64–74, Tables 49, 54), Power-Up Sequence (p.92), Table 103 (LPDDR4 rates), Tables 123–124 (PLL timing/AC), Tables 129–134 (transceiver), Qn_REFCLK pin description (p.129). https://www.efinixinc.com/docs/titanium135-ds-v1.9.pdf
- [intf] Efinix, *Titanium Interfaces User Guide* UG-TiINTF-v8.0, Nov 2026: PLL design-check rules (pp.210–215), Table 115, Fractional PLL interface (pp.216–226). https://www.efinixinc.com/docs/titanium-interfaces-ug-v8.0.pdf
- [pdr] Efinix, *PLL Dynamic Reconfiguration Core UG* v1.4. https://www.efinixinc.com/docs/pll-dynamic-reconfiguration-core-ug-v1.4.pdf
- [pcie-ug] Efinix, *Titanium PCIe Controller User Guide* v1.8: SRIS Operation (p.10), Clock Sources and temporary reference clock (p.72). https://www.efinixinc.com/docs/titanium-pcie-ug-v1.8.pdf
- [an063] Efinix, *AN 063: High-Speed Transceiver Design Guidelines* v1.3, June 2026: REFCLK input (Figs 2–3), PCIe Reference Clocks (Tables 4–6, Figs 9–10). https://www.efinixinc.com/docs/an063-high-speed-transceiver-design-guidelines-v1.3.pdf
- [n1156] Efinix, *Titanium Ti375 N1156 Development Kit UG* v1.5, Table 1 and edge-connector pinout. https://www.efinixinc.com/docs/ti375n1156-devkit-ug-1.5.pdf
- [si5351] Skyworks, *Si5351A/B/C-B* data sheet: features, Table 6 jitter, CLKIN 10–100 MHz, crystal 25/27 MHz. https://www.skyworksinc.com/-/media/Skyworks/SL/documents/public/data-sheets/Si5351-B.pdf
- [an619] Skyworks, *AN619 Manually Generating an Si5351 Register Map* rev 0.8: VCO 600–900 MHz, feedback 15–90, c ≤ 1 048 575, Multisynth 8–2048. https://www.skyworksinc.com/-/media/Skyworks/SL/documents/public/application-notes/AN619.pdf
- [si549] Skyworks, *Si549 Data Sheet* (front page). https://www.skyworksinc.com/-/media/Skyworks/SL/documents/public/data-sheets/si549-datasheet.pdf
- [cdce913] TI, *CDCE(L)913* SCAS849I, Aug 2024: VCO 80–230 MHz, jitter, §8.2.2.2 M/N/Pdiv ranges. https://www.ti.com/lit/ds/symlink/cdce913.pdf
- [cdce6214] TI, *CDCE6214* SNAS811A, July 2025: §7.3.2 PLL, §7.3.3 distribution, jitter. https://www.ti.com/lit/ds/symlink/cdce6214.pdf
- [pcm] TI, *PCM510xA* SLAS859C: §8.6 timing, §9.3.5.2 rate detect. https://www.ti.com/lit/ds/symlink/pcm5102a.pdf
- [adi-ez] ADI EngineerZone, "ADV7513 input pixel clock jitter tolerance" (ADI engineer reply; secondary to the data sheet). https://ez.analog.com/video/f/q-a/605894/adv7513-input-pixel-clock-jitter-tolerance
- [adv-ds snippet] ADV7513 data sheet, seen only as search-engine extracts (TMDS output clock 20–165 MHz, input video clock ≤ 165 MHz, 400 ps clock/data steps). The PDF itself could not be fetched. https://www.analog.com/media/en/technical-documentation/data-sheets/ADV7513.pdf
- [hrm] *Amiga Hardware Reference Manual*, "The WAIT Instruction / Vertical Beam Position" (PAL system clock 3 546 895 Hz; PAL fields 312/313 lines). https://discmaster.textfiles.com/file/18/Amiga%20Developer%20CD%20v2.1.iso/Reference/HTML/Hardware_Manual_guide/node004D.html

## Appendix: arithmetic

Python with `fractions.Fraction`, run 2026-12-21.

```python
fsc   = Fraction(443361875, 100)          # 4 433 618.75 Hz
amiga = fsc * Fraction(64, 10)            # 28 375 160 Hz exactly
# Efinix integer search: for N with FIN/N >= 16 MHz, C in 1..128,
#   K = round(target*N*C/FIN), require FPLL=FIN/N*K <= 4 GHz and
#   FPLL*O in [2.2, 5.5] GHz for some O in {1,2,4,...,128}; minimise |ppm|.
# Si5351: fVCO = 25 MHz * 36 = 900 MHz (integer feedback);
#   MS = Fraction(900e6 / target).limit_denominator(1_048_575)
#   28.37516 MHz -> MS = 22 500 000 / 709 379  (exact)
#   27.000   MHz -> MS = 100/3                 (exact)
#   12.288   MHz -> MS = 9375/128              (exact)
#   11.2896  MHz -> MS = 15625/196             (exact)
#   17.734475 MHz -> MS = 36 000 000 / 709 379 (exact)
#   27.000152 MHz (Amiga-locked) -> MS = 34 345 573 / 1 030 373, error -1.4e-14
```
