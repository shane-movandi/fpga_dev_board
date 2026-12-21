# Line-out audio DAC for FPGA I2S on the PCIe card

Research for issue #6 (map #1). Question: which stereo DAC should drive the 3.5 mm line-out from FPGA I2S, and what does it need (rails, MCLK, output stage, noise, price, prior art)?

Researched 2026-12-21. Datasheet facts come from the vendor PDFs linked below. Prices and stock change daily; treat those figures as snapshots.

## Answer

**Use the TI PCM5102A (PCM5102APWR, TSSOP-20).** It is the only candidate of the three that is still active. It needs no MCLK, because its PLL builds the system clock from BCK. It gives 2.1 Vrms ground-centred line-out with no DC-blocking capacitors. It runs from 3.3 V only. MiSTer's own AV board uses it the same way, from 3-wire I2S.

- **CS4344**: Cirrus lists the whole CS4344/45/48 family as **discontinued**. It also needs MCLK, gives only about 0.76 Vrms at 3.3 V, and needs DC-blocking capacitors. Reject.
- **WM8524**: Cirrus lists it as **NRND** (not recommended for new designs). It is otherwise comparable to the PCM5102A, but it needs MCLK. Reject.
- **Fallback (sigma-delta from the FPGA plus an RC filter)**: this is the default MiSTer analog path. It costs nothing but has worse noise. Keep it only as a no-DAC fallback; do not plan for it.

## Comparison

| | PCM5102A (TI) | CS4344 (Cirrus) | WM8524 (Cirrus/Wolfson) |
|---|---|---|---|
| Lifecycle | **Active** [ti-prod] | **Discontinued** [cs-prod] | **NRND** [wm-prod] |
| Analog supply | AVDD 3.3 V (3.0–3.46 V VCOM mode, 3.2–3.46 V VREF mode) [pcm §8.3] | VA 3.3 V or 5 V [cs p.1] | AVDD = LINEVDD 2.97–3.63 V [wm] |
| Other rails | CPVDD 3.1–3.46 V; DVDD 1.8 V or 3.3 V; LDOO is an internal 1.8 V LDO output (0.1 µF) [pcm §8.3, Table 12] | none (digital inputs referenced to VA: VIH ≥ 60 % VA) [cs] | none (single supply) [wm] |
| MCLK needed? | **No.** With SCK held low for 16 LRCK periods, an internal PLL derives SCK from BCK (32 or 64 BCK/LRCK) [pcm §9.3.5.3, Table 11] | **Yes.** MCLK/LRCK must be an integer ratio (e.g. 256×/384× at 48 kHz) [cs Table 1] | **Yes.** All common MCLK/fs ratios; characterised at 256 fs [wm] |
| Formats | I2S / left-justified (FMT pin) | One per part: 4344 = I2S, 4345 = LJ, 4348 = RJ16 [cs] | LJ / RJ / I2S (AIFMODE pin) [wm] |
| Full-scale output | 2.1 Vrms, ground-centred (charge pump) [pcm §6] | 0.65·VA Vpp: about 0.76 Vrms at 3.3 V, 1.15 Vrms at 5 V; centred on VQ = 0.5·VA [cs] | 2.1 Vrms (1.89–2.31), ground-referenced, DC servo [wm] |
| DC-blocking caps | None | Required (3.3 µF shown) [cs] | None [wm] |
| Min load | 1 kΩ [pcm §8.3] | 3 kΩ test load [cs] | 1 kΩ [wm] |
| SNR / DR | 112 dB / 112 dB; THD+N −93 dB [pcm §6] | DR 103 dB A-wtd at 3.3 V; THD+N −90 dB [cs] | SNR 106 dB; DR 104 dB; THD+N −89 dB [wm, wm-prod] |
| PSRR | not specified in datasheet | 50 dB at 1 kHz [cs] | 54 dB at 100 Hz/1 kHz [wm] |
| Power | 63 mW at 96 kHz, DVDD 3.3 V (about 19 mA at 3.3 V) [pcm §8.5] | — | 10.8 mA playback at 48 kHz [wm] |
| Package | TSSOP-20 | TSSOP-10 | TSSOP-16 |
| LCSC / JLC | C107671, JLC **Extended**; about $0.94–1.37 at qty 1–10 (snapshot) [lcsc-pcm, jlc-pcm] | C8952, JLC Extended; about $1.19–1.43; LCSC marks it discontinued [lcsc-cs, jlc-cs] | not checked (NRND) |

## PCM5102A design notes

**Clocking.** Wire only BCK, LRCK and DIN from the FPGA, and tie SCK to GND. The PLL starts when SCK stays low for 16 LRCK periods while BCK and LRCK are valid. "The internal PLL is disabled as soon as an external SCK is supplied" [pcm §9.3.5.3]. BCK must be 32 or 64 × fs (Table 11). At 48 kHz × 64 that is BCK = 3.072 MHz, which suits an FPGA audio PLL or a fractional divider.
- Datasheet rev C's changelog says "Removed 48kHz sample rate with PLL-generated clock" (p.25), yet Table 11 in the same revision still lists 48 kHz. MiSTer runs 48 kHz this way in the field (see Prior art). **Not verified**: whether TI has an erratum. Check 48 kHz at 64 fs on the first board.
- A shared 12.288 MHz audio MCLK from the FPGA is optional. Fit a 0 Ω/DNP option from an FPGA pin to SCK if pin budget allows. That is a cheap hedge.

**Control pins** (hardware only, no I2C) [pcm §7]:
- FMT low selects I2S.
- FLT low selects the normal-latency filter.
- DEMP low turns de-emphasis off.
- XSMT is soft mute (low) / un-mute (high). Drive XSMT from an FPGA GPIO, not a hard tie to 3.3 V. The core can then hold mute through configuration and reload, which avoids pops.

**Output filter.** Fit 470 Ω series plus 2.2 nF shunt per channel. This is the datasheet's recommended filter and its SNR test condition [pcm §8.5 note 3, Fig. 33]. Then add the 3.5 mm jack.

**Decoupling**: 0.1 µF on DVDD, LDOO and CPVDD; 2.2 µF flying cap CAPP–CAPM; 2.2 µF on VNEG; 0.1 µF + 10 µF on AVDD. These values are from MiSTer avbrd 1.2 [av]. They match the TI layout example. Place all of them close to the chip [pcm §12.1].

**Headphone drive.** None. The output is a line driver rated for ≥ 1 kΩ, so 16–32 Ω headphones are out of spec. If headphone use matters, add a headphone amp after the filter. TI's newer TAD5242 has a headphone mode: 62.5 mW into 16 Ω, 1 Vrms pseudo-differential, AVDD 1.8/3.3 V, HW control, VQFN-24 [tad]. **Not verified**: whether the TAD5242 runs from BCLK with no MCLK. The product page lists only "integrated PLL, auto clock detection". The map says "line-out", so keep PCM5102A unless a headphone requirement appears.

## Noise next to PCIe and switching regulators

- **Do not run AVDD/CPVDD straight from the slot 3.3 V.** The PCIe CEM spec allows +3.3 V ±9 % (3.0–3.6 V), above the PCM5102A's 3.46 V max for CPVDD/AVDD. **Not verified** against the CEM document in this research; the tolerance is from memory. It is also the noisiest rail on the card.
- Give the DAC its own low-noise LDO to 3.3 V. Load is about 20–30 mA. Feed it from the 12 V rail through a small LDO: (12 − 3.3) V × 30 mA ≈ 0.26 W. Or feed it from an intermediate buck rail of at least 4 V, with a ferrite and bulk cap. The power-tree ticket owns that choice.
- The PSRR is unspecified, so rely on the LDO plus the charge pump's own decoupling.
- MiSTer's forum builders put a linear regulator in front of PCM5102 modules to cut noise. This is anecdote only, from a search snippet; **not verified** beyond that.
- **Layout** [pcm §12.1]: one solid ground, with AGND and DGND tied at the chip. Keep clock traces away from OUTL/OUTR. Keep bypass caps tight.
- **Placement on this card (judgement, not sourced)**:
  - Put the DAC and jack at the bracket end, away from the PCIe edge fingers, the DDR, and the FPGA core buck.
  - Route the I2S lines as ordinary slow (≤ 3 MHz) single-ended signals.
  - Return the jack sleeve to the DAC ground area, not to the bracket chassis.
- The 3-wire PCM5102A interface removes the 12–24 MHz MCLK trace. TI names that as an EMI benefit [pcm §9.3.5.3].

## Rails and MCLK summary for the power-tree and clocking tickets

- One clean 3.3 V rail, about 30 mA, for AVDD, CPVDD and DVDD. Running DVDD at 1.8 V instead saves about 12 mW. The FPGA I/O bank that drives I2S must then be 1.8 V, or the inputs must be failsafe-checked. The inputs are "1.8 V or 3.3 V failsafe LVCMOS" [pcm p.1], so a 3.3 V bank is simplest.
- **No MCLK** needs to leave the FPGA for the line-out. The FPGA still needs an audio-rate clock internally. The same I2S stream (or its source) can feed HDMI audio, which the HDMI ticket decides.

## Prior art in retro FPGA boards

- **MiSTer AV board 1.2** (official): PCM5102, SCK tied to GND, FMT/FLT/DEMP to GND, XSMT to VCC, 470 Ω + 2200 pF output filter, single VCC [av].
- **MiSTer framework** (`sys_top.v`): when the I/O board signals an I2S DAC (SW[0] or MCP23009 present), `HDMI_SCLK`, `HDMI_LRCLK` and `HDMI_I2S` go out on the AUDIO_L/AUDIO_R/AUDIO_SPDIF pins. That is 3-wire I2S with **no MCLK**. Otherwise the same pins carry the sigma-delta DAC bits and S/PDIF [mister-top]. Their reference design therefore assumes a PCM5102-class DAC with no MCLK.
- Third-party MiSTer I2S add-ons, e.g. Crown Arcade's "I2S Board DIY KIT for MiSTer FPGA", are also PCM5102A based. Source is a shop listing found by search; **not fetched**.
- The MiSTer I/O board 6.1/9.2 PDFs show an "I2S" header and "Audio" net, but the DAC part name is not legible in the text layer. **Not verified** which DAC (if any) sits on the I/O board itself.

## Sources

- [pcm] TI PCM510xA datasheet SLAS859C (May 2015): https://www.ti.com/lit/ds/symlink/pcm5102a.pdf. Sections §6 (device comparison), §7 (pin functions), §8.3 (recommended operating conditions), §9.3.5.3/Table 11 (BCK PLL), §11 (power), §12.1 (layout).
- [ti-prod] TI product page (Active; suggests TAD5242 as newer alternate): https://www.ti.com/product/PCM5102A
- [cs] Cirrus CS4344/45/48 datasheet F2: https://statics.cirrus.com/pubs/proDatasheet/CS4344-45-48_F2.pdf
- [cs-prod] Cirrus product page, "Discontinued": https://www.cirrus.com/products/cs4344-45-48/
- [wm] Cirrus/Wolfson WM8524 datasheet: https://assets.ctfassets.net/w0svi3u2a63y/3G0NiLf4Grz6JfaxzG6J6D/2fea0ca9ce5f255a2383b1a393f29f45/wm8524-datasheet.pdf
- [wm-prod] Cirrus product page, "NRND": https://www.cirrus.com/products/wm8524/
- [tad] TI TAD5242 product page: https://www.ti.com/product/TAD5242
- [av] MiSTer AV board 1.2 schematic: https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/avbrd_1.2.pdf
- [mister-top] MiSTer Template `sys/sys_top.v` (audio_out / AUDIO_L/R mux): https://github.com/MiSTer-devel/Template_MiSTer/blob/master/sys/sys_top.v
- [lcsc-pcm] https://www.lcsc.com/product-detail/C107671.html; [jlc-pcm] https://jlcpcb.com/partdetail/PCM5102APWR/C107671. JLC page confirms Extended. LCSC price/stock is from search snapshots only; the live page did not render to the fetcher.
- [lcsc-cs] https://lcsc.com/product-detail/Digital-to-Analog-Converters-DAC_Cirrus-Logic-CS4344-CZZR_C8952.html; [jlc-cs] https://jlcpcb.com/partdetail/CirrusLogic-CS4344CZZR/C8952. Same caveat.
