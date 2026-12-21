# Fab capabilities for a PCIe Gen3 x4 card with a BGA FPGA

Answers issue #7: what JLCPCB- and PCBWay-class fabs can deliver for this board
(map #1). Researched 2026-12-21 from the fabs' own capability and help pages and
the PCI-SIG CEM spec (Rev 4.0 v1.0). Values marked **[unverified]** could not be
confirmed from a primary source. Check them on the live quote form before ordering.

## Board needs (from map #1 and CEM)

- Full-height, half-length add-in card: max length 167.65 mm. The standard-height
  card height is fixed at **111.15 mm ±0.13 mm** (CEM r4.0 §9, line 2335).
- Card thickness: **1.57 mm (0.062")** nominal. The CEM connector test fixture
  must be 1.57 mm across the fingers (§6.3.5.1). The insertion/removal test
  gauges are 1.70 mm and 1.44 mm thick (Table 46). That implies a card thickness
  window of about 1.44–1.70 mm (1.57 ±0.13). The ±0.13 is not stated as text;
  it sits in Figure 37, an image I could not read.
- Edge fingers (CEM §9.2.3): 3.91 mm long, top 5.6 mm above the card edge,
  nominal 0.39 mm gap to the chamfer region. PRSNT1#/PRSNT2# fingers are 3.20 mm.
  Fingers are required to have "bevels or chamfers as defined in Figure 37".
- Inner planes (CEM Figure 77): inner plane layers may extend **no further than
  2 mm into the edge-finger footprint**. Where they lie under the fingers, they
  must be at least **0.38 mm (15 mil)** below the finger copper.
- High-speed region (§9.2.2): every finger from A12/B12 onwards must be present
  and connected. On a x4 card that covers A12–A32 and B12–B32.
- Gold: CEM requires 30 µin gold over 50 µin nickel **only on cards used for the
  connector's environmental test** (§6.4, line 2069). It sets no plating rule for
  production cards. Hard gold of about 30 µin is still the sensible target for a
  card that will be reseated.
- Impedance: CEM channel budgets and fixtures are referenced to **85 Ω
  differential** throughout chapter 4/6. 85 Ω is the target for PCIe lanes.
  DDR3/DDR4 usually wants about 40–50 Ω single-ended and 80–100 Ω differential.

Source: PCI Express Card Electromechanical Specification Rev 4.0 v1.0 (PCI-SIG,
2019). Read from a mirror copy because the PCI-SIG copy is members-only:
https://billxiang.github.io/BillXiang-BookMarks/./书签工具栏/设备与驱动/PCI/PCIe/PCIe_CEM_SPEC_R4_V1_0_08072019_NCB.pdf
. CEM r4.0 is a superset of the Gen3 (r3.0) mechanicals for these items.

## Capability table

| Item | JLCPCB | PCBWay | Eurocircuits (alternative) |
|---|---|---|---|
| Layer count | 1–32. Impedance control on 4–32 [1] | 1–14 standard, 3–16 "normal" advanced [5] | not researched in depth |
| Thickness options | 0.4–4.5 mm. 1.6 mm standard [1]. Thickness tolerance ±10% for ≥1.0 mm | 0.2–3.2 mm, ±10% [5] | edge-connector boards 1.00–3.20 mm [9] |
| Min trace/space (1 oz) | 0.09/0.09 mm multilayer. "3 mil acceptable in BGA fan-outs" [1] | 4/4 mil inner, 5/6 mil outer (35 µm Cu) "normal" [5] | – |
| Min via (mech.) | 0.15 mm hole, 0.25 mm pad. 0.2 mm hole preferred. 0.1 mm hole at extra cost [1] | 0.15 mm (standard) / 0.20 mm (advanced) drill. Annular ring 0.15 mm [5] | – |
| Via-in-pad | Epoxy filled + capped, 0.15–0.55 mm. **Default on 6+ layers** [1]. Free VIP on 6-layer [4] | Plugged holes listed (0.2–0.4 mm 70% fill). Capped VIP not detailed on page [5] **[unverified]** | – |
| Blind/buried/HDI | HDI 1/2/3-step. Laser blind 0.075–0.125 mm. Buried 0.15–0.55 mm [1] | HDI 1+N+1 "normal", any-layer "medium" [5] | – |
| Min BGA pad | 0.2 mm (0.2–0.25 mm needs ENIG). Pad-to-trace ≥0.09 mm [1] | ENIG: ≥11 mil normal, 8–11 mil medium [5] | – |
| Impedance tolerance | ±10% standard, ±5% on request [1] | ±10% (±5 Ω at ≤50 Ω) [5]. Impedance page: "only sampling 100Ω differential impedance" [6] | – |
| Outline tolerance | ±0.2 mm routed (±0.1 mm precision), overall ±0.1 mm [1] | ±0.2 mm CNC [5] | – |
| Gold fingers | Bevel **30° or 45°** (30° recommended). Fingers are gold only when the board finish is ENIG [7]. Board/panel ≥50 mm per side. No copper in the bevel area [7] | Bevel 20/30/45/60°. Ni 120–150 µin, Au **1–30 µin "normal"**, 30–50 µin "medium" [5]. Hard gold is a listed finish [5] | Hard gold over nickel. 30° standard bevel, 20/45/60° special. 2 mm clearance from pads to the fingers [9] |
| BGA assembly pitch | Economic PCBA 0.5 mm min, Standard PCBA 0.3 mm min. X-ray for BGA, included in the quote [2] | 0.3 mm rigid with X-ray [8] | – |
| Assembly limits | Economic: 2/4/6 layers, 0.8–1.6 mm, standard stackups only, single-sided, 2–50 pcs. Standard: 1–32 layers, double-sided [2] | 10×10 to 250×500 mm. MOQ 5 pcs [8] | – |
| FPGA sourcing | JLC stock library, Global Sourcing (bought from distributors, 9–15 days), or consigned parts. Consigned parts are not tested, and JLC takes no liability for them [3] | Turnkey (no mark-up on parts), consigned (PCBWay's stated preference), or partial turnkey [8] | – |
| KiCad files | **No official** DRC/stackup file. Community `.kicad_dru` only (e.g. labtroll, Cimos) | Official `.kicad_dru`: generic DFM, plus a 6-layer set with 50 Ω SE / 90 Ω / 100 Ω diff rules. No stackup template [10]. KiCad plugin exists | – |

## Stackups

**JLCPCB publishes fixed impedance stackups** that it "strictly" follows [11].
The quote form exposes 4- and 6-layer stackups. 4-layer comes in 0.8–2.0 mm,
6-layer in 1.2/1.6/2.0 mm. Dk values: core 4.6, 7628 = 4.4, 3313 = 4.1,
2116 = 4.16, 1080 = 3.91. The calculator assumes Nan Ya NP-155F for 4–8 layers
and accepts 50–150 Ω differential targets, so 85 Ω is in range [12].

Example 1.6 mm options:

- `JLC04161H-7628` (4L default): 0.2104 mm 7628 prepreg, 1.065 mm core.
- `JLC04161H-3313`: 0.0994 mm prepreg, 1.265 mm core. A thin prepreg suits
  narrow 85 Ω pairs.
- `JLC06161H-3313` (6L): 3313 0.0994 / 2116 0.1088 / 3313 0.0994 mm prepregs,
  two 0.55 mm cores.
- `JLC06161H-1080`, `-2116A` and others: 19 six-layer options in all. See [11].
- **8-layer:** no stackup table on the public pages. JLC support says the stackup
  appears on the quote page once 8 layers + impedance control are selected.
  **[unverified]**: I did not open the quote form.

**PCBWay** publishes 4-layer 1.6 mm laminate structures (7628 Dk 4.74, 2116
Dk 4.45, core 4.6) [13]. Its 6/8-layer tables are not in the page text. Custom
stackups are built "according to your requirement". The impedance page only
claims sampling of 100 Ω differential [6]. Ask for 85 Ω explicitly and get a
written stackup back.

**CEM interaction:** on a 1.57 mm 4-layer board, the L2 plane sits about 0.1–0.2 mm
below the fingers. That breaks the 0.38 mm rule unless the planes stop within
2 mm of the finger footprint. This is a layout rule, not a fab limit: pull inner
planes back under the fingers on any stackup.

## BGA pitch

- **1.0/0.8 mm pitch:** fits the cheapest rules on both fabs. Dog-bone vias
  (0.15 mm hole / 0.25–0.3 mm pad) fit between 0.4 mm pads. One 0.09 mm trace
  per channel fits at 0.8 mm pitch. No via-in-pad or HDI is needed.
- **0.5 mm pitch:** needs via-in-pad (JLC epoxy filled + capped, free on 6L).
  It also needs JLC **Standard** PCBA, because Economic allows 0.5 mm only as the
  absolute minimum [2]. Expect HDI/microvias for a dense array **[unverified]**.
  This adds cost and risk for a hobby run.
- Recommendation: pick an FPGA package at **≥0.8 mm pitch**. CertusPro-NX,
  Artix-7 and Efinix Titanium all offer 0.8/1.0 mm parts. Confirm the exact
  package in the FPGA ticket.

## Pricing ballpark

- JLC advertises "5pcs 6-layer PCBs starts from $2", with free ENIG and free
  via-in-pad on 6-layer [4]. That is a promo for ≤100×100 mm.
- **[unverified]** For a 167×111 mm, 6-layer, 1.6 mm, impedance-controlled ENIG
  board with gold fingers and bevel, ×5: expect tens of US$ for bare boards.
  Expect about US$100–300+ for assembly with BGA X-ray, plus the FPGA itself
  (usually the biggest line item). Not quoted: the JLC/PCBWay quote forms are
  JavaScript and were not run. Get real quotes once the outline and BOM exist.
- PCBWay and Eurocircuits are typically higher per board than JLC for this spec
  **[unverified]**.

## Recommendation

1. **JLCPCB, 6-layer, 1.6 mm, a published `JLC06161H-*` stackup, ENIG, gold
   fingers with 30° bevel, Standard PCBA.** Reasons: published fixed stackups and
   a calculator that accepts 85 Ω, free via-in-pad on 6-layer, BGA X-ray
   included, and the cheapest route. A suggested 6-layer plan: S/G/S-PWR/G/S, or
   S/G/S/PWR/G/S for PCIe + DDR. Leave the exact plan to layout.
2. **Source the FPGA via JLC Global Sourcing or consignment.** It is unlikely to
   be in JLC's stock library **[unverified]**. Global Sourcing keeps JLC
   responsible for handling. Consignment adds freight/customs, and JLC takes no
   liability for the part.
3. **PCBWay as fallback** if you need true hard gold fingers (PCBWay lists Au up
   to 30 µin "normal") or a custom stackup. Request 85 Ω and a stackup sign-off
   by email. Use its official KiCad `.kicad_dru` (6-layer variant) as a starting
   DRC.
4. Use a **≥0.8 mm pitch BGA**. 0.5 mm pitch pushes into via-in-pad/HDI,
   Standard PCBA minimums and extra cost.

## Caveats

- JLC's gold-finger page says fingers are gold only with an ENIG finish. It gives
  no gold thickness, so **JLC gold fingers are probably ENIG (about 2 µin), not
  hard gold** [7]. Several JLC blog posts describe hard gold in general, but none
  shows it as a rigid-board order option. ENIG fingers wear with repeated
  insertion. That is acceptable for a card that is seated rarely, and a reason to
  choose PCBWay if it will be swapped often.
- JLC thickness range conflicts between pages (0.4–4.5 vs 0.4–3.2 mm). This does
  not matter at 1.6 mm.
- JLC's laminate help page cites free impedance testing at ±20%, while the
  capabilities page says ±10% controlled [1][14]. Assume ±10% for the build and
  ±20% for the free test coupon.
- The CEM figures came from Rev 4.0 (a superset of the 3.0 mechanicals). Exact
  Figure 37 tolerances (finger width, chamfer angle) are drawn, not written,
  so I could not extract them as text.
- PCBWay's 85 Ω behaviour and 6/8-layer stackup tables were not confirmed.
- Eurocircuits was only checked for edge connectors. It is a credible EU
  alternative with hard gold as the default on edge connectors, but expect
  higher prices.

## Sources

1. JLCPCB PCB capabilities: https://jlcpcb.com/capabilities/pcb-capabilities
2. JLCPCB PCBA capabilities: https://jlcpcb.com/capabilities/pcb-assembly-capabilities
3. JLCPCB parts sourcing / consignment: https://jlcpcb.com/help/article/pcba-parts-sourcing-instruction , https://jlcpcb.com/help/article/consignment-part-terms-conditions , https://jlcpcb.com/help/article/How-to-use-JLCPCB-Global-Sourcing-Parts-Service
4. JLCPCB 6-layer page: https://jlcpcb.com/resources/6-layer-pcbs
5. PCBWay PCB capabilities: https://www.pcbway.com/capabilities.html
6. PCBWay impedance control: https://www.pcbway.com/pcb_prototype/Impedance_control.html
7. JLCPCB gold fingers help: https://jlcpcb.com/help/article/jlcpcb-gold-fingers
8. PCBWay assembly capabilities: https://www.pcbway.com/assembly-capabilities.html
9. Eurocircuits edge connectors: https://www.eurocircuits.com/pcb-design-guidelines/edge-connectors/
10. PCBWay design rule files (KiCad .kicad_dru): https://www.pcbway.com/pcb_prototype/PCB_Design_Rule_Check.html
11. JLCPCB impedance stackups: https://jlcpcb.com/impedance
12. JLCPCB impedance calculator guide: https://jlcpcb.com/help/article/User-Guide-to-the-JLCPCB-Impedance-Calculator
13. PCBWay laminate structures: https://www.pcbway.com/multi-layer-laminated-structure.html
14. JLCPCB standard laminated structures: https://jlcpcb.com/help/article/multi-layer-pcb-standard-laminated-structures
15. PCI-SIG CEM r4.0 v1.0 (mirror): see "Board needs" above.
16. Community JLC KiCad rules (not official): https://github.com/labtroll/KiCad-DesignRules , https://github.com/Cimos/KiCad-CustomDesignRules
