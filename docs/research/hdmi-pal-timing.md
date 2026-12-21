# HDMI at native PAL timing, with HDMI audio

Research for issue #5 (map #1). Question: how should the card drive HDMI at **PAL timing** (15.625 kHz / 50 Hz), given that PAL dot clocks are below the TMDS minimum? Which modes do TVs accept, what does pixel repetition cost, and should the FPGA drive TMDS directly or through a transmitter chip? Audio and licensing are included.

Researched 2026-12-21. Spec facts come from the CEA-861-B text, chip facts from vendor datasheets and product pages, and MiSTer facts from its source code. Anything marked **[unverified]** could not be confirmed from a primary source in this session. Prices are snapshots.

## Answer

**Use an ADV7513 HDMI transmitter, fed from the FPGA as 24-bit parallel RGB plus I2S.** Send the emulated machine's raster as **CEA-861 VIC 23/24 (720(1440)x288p @ 50 Hz)** with 2x pixel repetition. Read the sink's EDID over the ADV7513's DDC master. When the sink does not list VIC 23/24, fall back to **VIC 17/18 (720x576p @ 50 Hz)** made by a **one-line line doubler**. Every 50 Hz CEA-861 sink must accept 576p. Both paths stay pixel-by-pixel with no framebuffer.

- **Why 288p is legal:** CEA-861-B defines VIC 23/24 with 312, 313 or 314 total lines (50.080 / 49.920 / 49.761 Hz), all at 15.625 kHz and 27.000 MHz with each pixel sent twice [cea Table 4, §4]. The **313-line variant matches a non-interlaced PAL machine line for line.** It is a standard format, but an **optional** one [cea §4, Table 3].
- **Why the fallback is 576p, not 576i:** 576p is the only 50 Hz format a sink *must* support [cea §4]. 576i (VIC 21/22) is optional too, and progressive 288-line material sent as 576i fields gets deinterlaced by the TV. Keep 576i for the emulated machine's own interlaced modes (for example Amiga lace).
- **Why a transmitter chip:** the tentative FPGA (CertusPro-NX) has **no TMDS I/O standard** [cpnx]. The ADV7513 also does the parts that cost RTL effort: pixel repetition (register 0x3B), AVI InfoFrame, audio packetising with N/CTS clock regeneration, I2S/S/PDIF input, HPD and EDID read. MiSTer has shipped all of this on the same chip for years [mister-video].
- **Latency:** pixel repetition adds none, since the 2x clock is generated inside the line. The 576p line doubler adds at most one source line (64 µs). The TV's own processing of 288p/576i dominates and is **[unverified]** per model.
- **Licensing:** HDMI is not royalty-free. The maker of a finished end-user HDMI product must be an HDMI Adopter, whether TMDS comes from a chip or from the FPGA [hdl-util]. A hobby run that is never sold carries little practical risk, but this is **[unverified]** legal ground. DVI mode drops the HDMI-only features (audio, InfoFrames) [hdl-util, mister-ini].

## The clock problem and how CEA-861 solves it

| Signal | Pixel clock | Notes |
|---|---|---|
| PAL 576i/288p (BT.656 grid) | 13.5 MHz | below the interface minimum |
| VIC 21/22 576i, VIC 23/24 288p | **27.000 MHz** (1728 total x 1440 active, pixel sent 2x) | [cea Table 4] |
| VIC 17/18 576p | 27.000 MHz (864 total x 720 active) | 31.25 kHz; mandatory for 50 Hz sinks [cea §4] |
| Amiga PAL SHRES / HIRES / LORES dot clocks | ~28.375 / 14.19 / 7.09 MHz | **[unverified]** here; from general Amiga documentation |

- CEA-861-B §4: for 720x576i and 720x288p, "the pixels are double clocked for each line to meet the minimum speed requirements of the interface" [cea]. The (2880) formats (VIC 25–28) allow variable repetition, signalled by the source [cea].
- The AVI InfoFrame Pixel Repeat field (Data Byte 5, PR3:0) "shall be set correctly no matter what video format is being transmitted"; 0001 means each pixel is sent twice [cea Table 14].
- The IT66121 datasheet says the same: "The original pixel clock of 480i is 13.5MHz. HDMI standard mandates that a 27MHz pixel clock be used and pixel repeating is employed" [it66121].
- edid-decode's VIC table carries the same numbers (VIC 21–24: 1440 active, 27000 kHz, hfp/hs/hbp 24/126/138) [edid-decode].
- The exact HDMI minimum TMDS clock (25 MHz) comes from the HDMI specification, which was not read. **[unverified]** The 25 MHz lower bound in the IT66121 datasheet [it66121] is consistent with it.

### Amiga dot clocks do not land on the 27 MHz grid

A 313-line Amiga frame matches VIC 23 vertically, and its line rate is about 15.625 kHz **[unverified]**. Its pixel clock is not 27 MHz: about 28.375 MHz SHRES, a 1816-clock line, versus 1728 for VIC 23 **[unverified]**. There are two ways round this:

1. **Send the native clock and signal VIC 23 anyway.** The TMDS clock is then ~28.4 MHz with a 1816-pixel line. HDMI sinks lock to the TMDS clock, and many measure timing rather than trusting the VIC. Whether a given TV accepts a VIC 23 that is 5 % fast is **[unverified]**. MiSTer's ADV7513 path sends the core's own clock in this way, but only to DACs [mister-top, mister-dv].
2. **Resample each line to 27 MHz in a line buffer.** The output is exact VIC 23 timing, and latency is a fraction of a line. Raster effects survive, because the output still follows the input line by line.

Plan for (2) in the core's video shell, and keep (1) as a menu option.

## Which modes TVs actually accept

- **Mandatory:** 640x480p60 and, for 50 Hz sinks, 720x576p50 [cea §4].
- **Optional:** 576i50, and all the "new 861B low-resolution progressive" formats, including 288p [cea §4]. The source "shall read the EDID to determine if the specific (2880) format is supported before it sends it" [cea].
- **Field reports (not primary):** some modern TVs give no picture from a 288p (312–314-line) HDMI signal, though they show the same console over SCART/YPbPr [vgp-312p]. Some TVs treat 240p as 480i over analog inputs [hdrv-240p]. No primary compatibility list exists. **Treat 288p acceptance as per-model, and design around the EDID.**
- **MiSTer avoids the problem altogether for TVs.** Its normal HDMI path goes through a scaler (`ascal`) to a standard mode (720p/1080p/576p, etc.). `vsync_adjust=1/2` adds frame-rate matching and a single-buffer low-latency mode [mister-ini]. Its `direct_video=1` mode puts the core's native timing on HDMI, and MiSTer says to "use only with VGA converters" [mister-ini]. The MiSTer wiki says HD TVs "require a standard HDMI signal" and will not work in that mode [mister-dv]. So MiSTer gives **no evidence** that TVs take native 15 kHz HDMI. This card's native-timing goal goes further than MiSTer does.

## Direct FPGA TMDS vs transmitter chip

| | Direct TMDS from FPGA | ADV7513 (ADI) | IT66121FN (ITE) | TFP410 (TI) |
|---|---|---|---|---|
| What it is | 10b serialiser + I/O | HDMI 1.4 Tx | HDMI Tx | DVI 1.0 Tx |
| Clock range | set by I/O; 27–28.4 MHz needs 270–284 Mb/s per lane | up to 165 MHz [adv-prod] | 25–165 MHz [it66121] | up to 165 MHz; min not on product page [tfp410] |
| Pixel repetition | must be written in RTL (hdl-util/hdmi lists it as to-do) [hdl-util] | yes; reg 0x3B auto or manual, with 2x input clock multiply [mister-video] | PCLK x0.5/1/2/4 [it66121] | no (DVI) |
| Audio | must be written in RTL: data islands, ACR (hdl-util lists ACR as to-do) [hdl-util] | 8-ch I2S + S/PDIF, no MCLK needed [adv-prod, adv-ds] | 4 I2S (8 ch) to 192 kHz/24-bit, S/PDIF, MCLK optional [it66121] | **none** [tfp410] |
| HPD / DDC | FPGA I/O + external level shift/ESD | DDC master for EDID; HPD input [mister-video] | yes [it66121] | — |
| Package | — | LQFP-64 [lcsc] | QFN-64 9x9 [it66121] | HTQFP-64 [tfp410] |
| Price (LCSC/JLC snapshot) | I/O + ESD chip | ~$3.8–6.9 at qty 1, ~$2.5–3.7 at tray [lcsc, jlc] | **[unverified]** | **[unverified]** |
| Lifecycle | — | in production; not confirmed on the ADI page (fetch failed) **[unverified]** | **[unverified]** | Active [tfp410] |
| Prior art | hdl-util/hdmi; many ECP5/Artix boards | MiSTer DE10-Nano | Radxa Rock Pro, various SBCs | — |

**TFP410 is out.** It has no audio, and audio over HDMI is a fixed requirement.

### FPGA I/O for direct TMDS

- **CertusPro-NX:** its I/O standard tables list **no TMDS**. True LVDS exists only in banks 3/4/5, where VCCIO is 1.8 V. The 3.3 V banks (0, 1, 2, 6, 7) offer emulated outputs only: LVCMOS33D (a complementary pair of single-ended drivers), and LVDS25E/SubLVDSE at up to 400 Mb/s. LVCMOS33 is rated to 200 MHz [cpnx §3.12–3.13]. 270–284 Mb/s per lane is inside those limits. The levels are not TMDS-compliant, because TMDS is current-mode into a 3.3 V termination at the sink. ULX3S-style ECP5 boards work like this in practice **[unverified for CertusPro-NX]**.
- **Artix-7 / Spartan-7:** they have a native **TMDS_33** I/O standard, in HR (3.3 V) banks only [ds189]. It is used for direct HDMI on Digilent-class boards [e14-arty].
- **Efinix Titanium:** no TMDS standard was found in the Titanium I/O docs that were checked. **[unverified]** (absence not proven)
- **Protection either way:** the HDMI connector still needs ESD, DDC level shifting and a current-limited 5 V supply. TI's TPD12S016 does all three in one part: ±8 kV IEC ESD on the TMDS lines, auto-direction I2C/CEC level shift, a 55 mA 5V_OUT load switch, and CT_HPD control [tpd12s016].
- **Direct TMDS saves** the transmitter IC (~$3–6). It **costs** a TMDS-compliance gamble on Lattice, a custom pixel-repetition + data-island + ACR + InfoFrame encoder (hdl-util/hdmi has neither repetition nor ACR done [hdl-util]), and an ESD companion chip anyway.

## Audio over HDMI

- **ADV7513:** I2S (stereo up to 7.1), S/PDIF, no separate MCLK [adv-prod, adv-ds]. MiSTer feeds it from FPGA I2S (`HDMI_I2S`, `HDMI_SCLK`, `HDMI_LRCLK`). It sets I2S mode with register 0x0A, the sample rate with 0x15, and N = 6144 (48 kHz) or 12288 (96 kHz) in registers 0x01–0x03 [mister-top, mister-video].
- **Share the I2S bus with the line-out DAC.** The PCM5102A chosen in #6 takes the same 3-wire I2S without MCLK, so one FPGA I2S master can feed both.
- **Audio clock:** the ADV7513 builds ACR (CTS) from the TMDS clock. With a 49.92 Hz video clock unrelated to 48 kHz, the transmitter measures CTS in hardware. Exactly how the ADV7513 does this was not checked in the datasheet. **[unverified]**
- **DVI mode loses audio.** The MiSTer ini says "Audio won't be transmitted through HDMI in DVI mode" [mister-ini], and hdl-util says `DVI_OUTPUT` "disables HDMI-only logic, such as audio" [hdl-util].

## Licensing for a hobby board

- hdl-util/hdmi quotes HDMI LA: the manufacturer of the finished end-user product "MUST be a licensed HDMI Adopter". That applies whether TMDS comes from an FPGA or from a chip [hdl-util].
- hdmi.org's adopter page gives no public fee figures [hdmi-adopter]. A secondary source quotes a low-volume tier (≤10k units) of about $5k/year plus a $1/unit admin fee, and a $0.15/unit royalty, falling to $0.05 or $0.04 with logo/HDCP [symmetry]. **[unverified]** against HDMI LA's current schedule.
- The adopter licence includes the right to use the HDMI trademarks [hdmi-adopter]. A non-adopter board should avoid the "HDMI" name and logo on silkscreen and bracket. Labelling the port "DVI" or "digital video" is common practice, not legal advice. **[unverified]**
- HDCP is not needed (MiSTer turns it off, register 0xAF [mister-video]).

## Caveats and open items

1. **No primary data on TV acceptance of 288p over HDMI.** Prototype early: an ADV7513 eval board or a MiSTer with a custom `video_mode`, against the TVs you care about.
2. **The ADV7513 datasheet and programming guide could not be fetched** (ADI site timed out). Its minimum input clock with 2x/4x manual repetition, and its CTS handling, are taken from MiSTer's working register settings, not from the datasheet text.
3. **Amiga timing figures** (28.375 MHz, 1816 clocks per line, 313 lines) are from general knowledge here. Confirm them against the core RTL or Amiga hardware docs before choosing between the pass-through and resample paths.
4. **Licensing amounts and obligations** are second-hand. Resolve this with HDMI LA if the board is ever sold.
5. **IT66121FN price and lifecycle** were not checked. It is a cheaper drop-in alternative if the ADV7513 supply dries up (same I2S, pixel repetition and 25–165 MHz range).

## Sources

- [cea] EIA/CEA-861-B (May 2002), §4 and Tables 3, 4 and 14 — https://archive.org/download/CEA-861-B/CEA-861-B.pdf
- [edid-decode] edid-decode `parse-cta-block.cpp`, VIC table — https://android.googlesource.com/platform/external/edid-decode/+/dba5e5c/parse-cta-block.cpp
- [it66121] ITE IT66121FN datasheet v0.99 — https://dl.radxa.com/rock_pro/docs/hw/ds/IT66121FN_Datasheet_v0.99_NoRestriction_.pdf
- [adv-prod] ADI ADV7513 product page — https://www.analog.com/en/products/adv7513.html
- [adv-ds] ADI ADV7513 datasheet (via search snippet; the direct fetch failed) — https://www.analog.com/media/en/technical-documentation/data-sheets/ADV7513.pdf
- [tfp410] TI TFP410 product page — https://www.ti.com/product/TFP410
- [tpd12s016] TI TPD12S016 product page / datasheet SLLSE96F — https://www.ti.com/product/TPD12S016 , https://www.ti.com/lit/pdf/sllse96
- [cpnx] Lattice CertusPro-NX Family Preliminary Data Sheet FPGA-DS-02086-0.81, §3.12–3.13 — https://static.chipdip.ru/lib/724/DOC030724073.pdf (mirror of the Lattice document)
- [ds189] AMD Spartan-7 data sheet DS189, DC input/output levels (TMDS_33; 3.3 V standards HR banks only) — https://docs.amd.com/r/en-US/ds189-spartan-7-data-sheet/DC-Input-and-Output-Levels
- [e14-arty] element14, Arty S7 HDMI port with TMDS_33 — https://community.element14.com/technologies/fpga-group/b/blog/posts/arty-s7---imaging-system-part-3-adding-a-physical-hdmi-port-to-arty-s7
- [hdl-util] hdl-util/hdmi README — https://github.com/hdl-util/hdmi
- [mister-video] MiSTer Main `video.cpp` (ADV7513 init: 0x0A/0x15/0x01–0x03 audio, 0x3B pixel repetition, 0xAF HDCP off) — https://github.com/MiSTer-devel/Main_MiSTer/blob/master/video.cpp
- [mister-top] MiSTer Template `sys/sys_top.v` (direct-video clock mux to `HDMI_TX_CLK`, HDMI I2S) — https://github.com/MiSTer-devel/Template_MiSTer/blob/master/sys/sys_top.v
- [mister-ini] MiSTer `MiSTer.ini` (direct_video, dvi_mode, video_mode, vsync_adjust) — https://github.com/MiSTer-devel/Main_MiSTer/blob/master/MiSTer.ini
- [mister-dv] MiSTer wiki, Direct Video — https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Direct-Video
- [lcsc] LCSC C408901 ADV7513BSWZ — https://www.lcsc.com/product-detail/C408901.html
- [jlc] JLCPCB part C408901 — https://jlcpcb.com/partdetail/AnalogDevices-ADV7513BSWZ/C408901
- [hdmi-adopter] HDMI Adopter overview — https://www.hdmi.org/adopter/index
- [symmetry] Symmetry Electronics, HDMI licensing costs (secondary) — https://symmetryelectronics.com/blog/what-are-the-licensing-costs-associated-with-hdmi
- [vgp-312p] VideoGamePerfection forum, OSSC 312p signal problem (field report) — https://videogameperfection.com/forums/topic/need-advice-problem-with-312p-signal/
- [hdrv-240p] HD Retrovision, "More information than you need about 240p" (field report) — https://www.hdretrovision.com/240p
