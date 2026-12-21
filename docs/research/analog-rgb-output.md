# Analog RGB output at 15 kHz PAL timing

Research for issue #4: *What analog RGB circuit and connector gives clean 15 kHz PAL output from the FPGA?*

Trust labels: **[DS]** read in a manufacturer datasheet. **[SCH]** read in a published schematic. **[DERIVED]** calculated from [DS] figures. **[UNVERIFIED]** taken from secondary or community sources, or not checked. Treat these as open items.

## Answer

- **DAC:** a triple 10-bit current-output video DAC from the ADV7123 family. Drive the top 8 bits from the FPGA, which covers the AGA 24-bit palette, and tie the 2 LSBs low. Clock it at the core pixel clock. No buffer is needed for one doubly terminated 75 Ω load.
- **Sync:** the FPGA generates separate HSYNC and VSYNC plus composite sync (CSYNC). It drives them as 3.3 V logic on the DE-15 H/V pins, with CSYNC selectable onto the HSYNC pin (RGBS mode), as MiSTer does. Leave sync-on-green available but off by default: the ADV7123 `SYNC` pin does it for free.
- **Connector:** DE-15 (VGA) on the bracket, with a jumper- or FPGA-switched +5 V on pin 9, as MiSTer does. SCART goes through a passive breakout cable that derives the pin 16 blanking voltage from that +5 V and attenuates CSYNC.
- **Optional line driver:** a TI THS7374 between DAC and connector gives ESD isolation, drive for 2 loads and a 9.5 MHz reconstruction filter. Its `BYPASS` pin must be FPGA-controlled, because the filter would soften Amiga super-hires pixels.

## 1. Options compared

| Option | Bits/ch | FPGA pins | Output level accuracy | Extra parts | Notes |
|---|---|---|---|---|---|
| ADV7123 (ADI), triple 10-bit, 330 MSPS max | 10 | 24 data (8 used/ch) + CLK + BLANK + SYNC = 27 | Set by one RSET resistor; DNL ±1 LSB at 10 bits [DS] | RSET, COMP cap, VREF (internal on some variants, see below), 3× 75 Ω | Widely used on FPGA dev boards, e.g. Terasic DE1/DE2 [UNVERIFIED: inferred from course datasheet copies] |
| Pin-compatible '7123 clones (HTCSEMI HT7123ARQZ, GOTECOM GM7123) | 10 | same | [UNVERIFIED] | same | LCSC lists the HT7123 as "triple 10-bit, 330 MHz ... internal 1.235 V reference". GM7123 datasheet on LCSC (Chinese) says 3.3 V, LQFP-48 [UNVERIFIED pin-compatibility] |
| R-2R / binary-weighted resistor ladder from FPGA pins | 6 in practice | 18–24 + sync | Limited by resistor tolerance and FPGA output-driver resistance. MiSTer uses 1 % resistors at 6 bits [SCH] | 18–24 resistors (arrays) | Cheapest. 8 bits/ch would need ~0.1 % resistors and still depends on the driver R<sub>on</sub>, which varies with process, voltage and temperature [DERIVED: 1 LSB at 8 bits is 0.4 %] |
| SD video encoder (e.g. ADV739x) | — | — | — | — | Out of scope here. Revisit for the deferred composite/S-video ticket [UNVERIFIED] |

**Bit depth.** AGA uses a 24-bit palette (8 bits per channel). A 6-bit ladder like MiSTer's drops the 2 LSBs. The ADV7123 resolves 10 bits per channel, with INL/DNL within ±1 LSB at 10 bits on a 3.0–3.6 V supply [DS]. 8 bits from the FPGA is therefore exact to better than 1/4 LSB.

## 2. ADV7123 facts (datasheet Rev. D)

Source: ADV7123 datasheet Rev. D, ADI product page <https://www.analog.com/ADV7123>. analog.com did not respond during this research, so the text was read from a copy of Rev. D hosted by Cornell ECE5760: <https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/ADV7123.pdf>.

- Triple 10-bit DAC, 330 MSPS max. Speed grades are 140, 240 and 330 MHz. 48-lead LQFP [DS]. The PAL pixel clocks of interest are 7–28.4 MHz, well inside the 140 MHz grade.
- Supply: 5 V ±5 % or 3.0–3.6 V. Both supply columns are specified [DS]. Use 3.3 V to share the FPGA I/O rail.
- Digital inputs: "TTL compatible", V<sub>IH</sub> = 2.0 V min [DS]. 3.3 V LVCMOS from the FPGA bank is fine. A 2.5 V bank would be marginal.
- `BLANK` (pin 11): a logic 0 forces all outputs to blanking level and ignores pixel data. It is latched on the rising CLOCK edge [DS].
- `SYNC` (pin 12): a logic 0 switches off a 40 IRE current source that is internally connected to IOG, which gives sync-on-green. Tie it to 0 if SOG is not wanted [DS].
- Outputs IOR/IOG/IOB are high-impedance current sources that "directly drive RS-343A and RS-170 video levels into a doubly terminated 75 Ω load". The complementary outputs must see similar loads [DS].
- RSET: `IOR, IOB (mA) = 7989.6 × VREF / RSET`. `IOG = 11,445 × VREF / RSET` when SYNC is used. RSET = 530 Ω for RS-343A levels [DS].
  - [DERIVED] 0.7 V into 37.5 Ω (75 Ω source + 75 Ω load) is 18.67 mA. With VREF = 1.235 V that gives RSET ≈ 528 Ω, which agrees with the datasheet's 530 Ω.
- Analog supply current is 67 mA typ / 72 mA max at RSET = 560 Ω [DS]. That is ~0.25 W at 3.3 V, negligible against the 25 W budget.
- **VREF:** the Rev. D block diagram shows an external VREF input (1.235 V in all spec tables). [UNVERIFIED] Check whether the chosen variant or clone has an internal reference, or fit a 1.2 V shunt reference (ADI applications use an AD1580-class part).

**Price/availability [UNVERIFIED]:** a search snippet of ADI's product page gives a 1ku price of ~$5.37. LCSC lists ADV7123KSTZ140-RL (C172724) at ~$27 in single units from a reel. The HT7123ARQZ clone (C2886392) showed ~$3.22 in a search snippet, but the LCSC page fetched without price or stock. ADI's lifecycle status could not be read because the site did not answer.

## 3. Reference design: MiSTer analog I/O board

Source: MiSTer `iobrd_6.1.pdf` schematic, dated 06.02.2020: <https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/iobrd_6.1.pdf>. The repo also holds rev 9.2.

- **DAC:** 6 bits per channel, built as R/2R resistor networks (RN1–RN11). Schematic note: "tolerance 1 %. Tested with: R=240, 2R=475 AND R=300, 2R=604" [SCH].
- Outputs go straight from the ladder to DE-15 pins 1/2/3 with no buffer [SCH].
- **Sync:** HSync and VSync go to DE-15 pins 13/14 through 100 Ω series resistors [SCH, read from the image]. A SOG switch (Override/Auto) and a BC847 NPN transistor add sync to green [SCH]. [UNVERIFIED] Whether the core puts CSYNC on the HSync line in RGBS mode: the MiSTer `ini` `composite_sync` option is the community-documented mechanism, but it was not checked in source.
- **VGA pin 9 power:** jumper P8 selects 3.3 V, 5 V or off for DE-15 pin 9 ("VGA_PWR") [SCH]. [UNVERIFIED] This powers active/passive VGA-to-SCART cables (pin 16 blanking). That is community use, not on the schematic.
- Schematic note: "All signals are LVTTL 3.3V! Do not pull up to 5v!" [SCH].
- Takeaway: MiSTer shows that the DE-15 + breakout-cable approach works for 15 kHz RGB to CRTs and SCART TVs. Its 6-bit ladder is the part to improve on for AGA.

## 4. Sync handling and SCART requirements

| Signal | Requirement | Source | How to meet it |
|---|---|---|---|
| RGB level | 0.7 Vpp into 75 Ω | RS-343A levels as specified in ADV7123 [DS] | RSET ≈ 530 Ω, 75 Ω termination at the DAC (doubly terminated) |
| Separate H/V | TTL/3.3 V on DE-15 pins 13/14 for VGA monitors and RGBHV CRTs | MiSTer [SCH] | FPGA 3.3 V outputs via ~100 Ω series R |
| CSYNC to SCART | TVs take sync from SCART pin 20 (composite video in); the usual practice is ~0.3 V sync (CVBS-like) into 75 Ω | [UNVERIFIED] EN 50049 / IEC 60933-1 not read (paywalled). Secondary: Wikipedia SCART, pinouts.ru | Attenuate in the cable or on the board, e.g. series R + 75 Ω load. Optionally buffer through the THS7374 4th channel |
| SCART pin 16 (RGB/fast blanking) | 0–0.4 V = composite, 1–3 V = RGB, into 75 Ω | [UNVERIFIED] secondary sources agree (Wikipedia SCART, pinouts.ru) | From +5 V: a series R of 50–300 Ω into 75 Ω lands in 1–3 V [DERIVED]. Put it in the breakout cable, fed from DE-15 pin 9 |
| SCART pin 8 (status/aspect) | ~0–2 V off, ~4.5–7 V 16:9, ~9.5–12 V 4:3 | [UNVERIFIED] sources disagree on the 16:9 window | Only +5 V reaches the cable, which would sit in the 16:9 window. Leave it unconnected and have users select the AV input manually. Board +12 V is available from the slot, but do **not** put it on DE-15 pin 9 (VGA monitors expect +5 V there) |
| Sync-on-green | Optional, for PVM/BVM monitors that need it | ADV7123 `SYNC` pin [DS] | FPGA drives `SYNC`. Keep it off by default because SOG upsets many SCART TVs and VGA monitors [UNVERIFIED] |

## 5. Buffering and filtering

- An ADV7123 into a doubly terminated 75 Ω load needs **no buffer** [DS].
- **THS7374** (TI, active, TSSOP-14): 4-channel SDTV amplifier, +3 V to +5 V single supply, 6 dB gain, rail-to-rail output, drives 2 lines per channel. 6th-order 9.5 MHz Butterworth filter (−1 dB at 8.2 MHz, 54 dB down at 27 MHz). Filter `BYPASS` mode gives 150 MHz. DC-coupled input mode with a 300 mV output shift. Application list includes "Low-Cost SCART Systems". `DISABLE` and `BYPASS` must not float [DS]. Sources: <https://www.ti.com/product/THS7374>, datasheet SLOS590B <https://www.ti.com/lit/gpn/THS7374>.
  - 4 channels = R, G, B + CSYNC. This one part buffers everything SCART needs.
  - [DERIVED] Amiga hires is 35 ns pixels (~14.19 MHz pixel rate, ~7.1 MHz fundamental), which passes the 8.2 MHz −1 dB point. Super-hires is ~28.4 MHz, ~14.2 MHz fundamental, which the filter would attenuate. Drive `BYPASS` from an FPGA pin per video mode.
  - With a buffer, terminate the DAC locally (37.5 Ω equivalent, or a 75 Ω load at the DAC with the buffer gain set accordingly), then use series 75 Ω at the buffer outputs. The exact DAC load resistor depends on the THS7374 input mode [UNVERIFIED, not computed].
- **THS7316** (3-ch, 36 MHz HD filter) is not a fit for 15 kHz with SCART sync. Use the THS7374 [DS from the TI search summary].
- ESD: fit TVS diodes on the DE-15 lines, since the connector is user-accessible [UNVERIFIED part choice].

## 6. Connector on a PCIe bracket

| Connector | Fit on full-height bracket | Pros | Cons |
|---|---|---|---|
| **DE-15 (VGA), recommended** | Yes, common on graphics cards [UNVERIFIED dimension check] | Carries R/G/B, H, V and +5 V (pin 9). Standard VGA-to-SCART and VGA-to-BNC cables exist. Same approach as MiSTer [SCH] | Pin 8 status voltage (4:3) not achievable from +5 V |
| Mini-DIN (8/9-pin) | Yes, smaller | Saves bracket space | No standard RGB pinout, so a custom cable is always needed [UNVERIFIED] |
| SCART socket on bracket | Doubtful: socket ~48 mm long, needs vertical mounting on a 120 mm bracket shared with HDMI and 3.5 mm [UNVERIFIED] | Direct to TV, could drive pin 8 from +12 V | Large, uncommon PCB footprints. Rules out VGA monitors |
| SCART via breakout from DE-15 | — | Pin 16 from pin 9 +5 V. CSYNC attenuator in the cable | Cable is board-specific (document the pinout) |

## 7. Open items for the board spec

1. Confirm ADV7123 vs. HT7123/GM7123 pin-compatibility and VREF arrangement before choosing the BOM part [UNVERIFIED].
2. Read EN 50049-1 / IEC 60933-1 for SCART pin 16/8/20 levels, or measure a known-good MiSTer cable [UNVERIFIED].
3. Check ADV7123 lifecycle and real stock at JLCPCB/LCSC at BOM time [UNVERIFIED].
4. FPGA bank voltage: the DAC needs V<sub>IH</sub> ≥ 2.0 V, so put video on a 3.3 V bank. This feeds the FPGA selection ticket.
5. Decide whether to fit the THS7374 (≈ +1 part, gives ESD and filter isolation) or drive the DE-15 directly from the DAC.

## Sources

- ADV7123 datasheet Rev. D (ADI). Product page <https://www.analog.com/ADV7123>. Copy read: <https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/ADV7123.pdf>
- TI THS7374 product page and datasheet SLOS590B: <https://www.ti.com/product/THS7374>, <https://www.ti.com/lit/gpn/THS7374>
- MiSTer I/O board schematic rev 6.1: <https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/iobrd_6.1.pdf>
- LCSC listings: ADV7123KSTZ140-RL <https://www.lcsc.com/product-detail/C172724.html>, HT7123ARQZ <https://www.lcsc.com/product-detail/C2886392.html>, GM7123 datasheet <https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/1809031712_GOTECOM-GM7123_C46267.pdf>
- Secondary, for SCART levels only (not primary): <https://en.wikipedia.org/wiki/SCART>, <https://pinouts.ru/Audio-Video-Hardware/Scart.shtml>
