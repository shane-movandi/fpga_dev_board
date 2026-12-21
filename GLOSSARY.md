# FPGA Retro Emulation Board

A PCIe add-in card whose FPGA runs cycle-accurate recreations of old computer systems and drives video straight to a display at the original timing, so software that depends on mid-scanline changes works.

## Language

**Emulated machine**:
The old computer system (CPU, video chip, memory map) recreated cycle-accurately inside the FPGA.
_Avoid_: Emulator, guest

**Core**:
One FPGA design that implements one emulated machine.
_Avoid_: Bitstream, image

**Host**:
The PC the card is plugged into; it supplies storage, configuration and UI over PCIe, but never takes part in emulated time.
_Avoid_: Server, controller

**Raster effect**:
A visible result of software changing video state (sprites, palette, registers) while the beam is partway through a frame or scanline.
_Avoid_: Racing the beam (as a noun), mid-line trick

**PAL timing**:
Video timing of 15.625 kHz line rate and 50 Hz field rate (625-line interlaced or ~312-line progressive), emitted pixel-by-pixel in step with emulated time.
_Avoid_: PAL rates, 50 Hz mode

**Board spec**:
The locked set of hardware choices (FPGA part, memory, video outputs, PCIe link, power, clocking, form factor, fab class) needed to start schematic capture.
_Avoid_: Requirements doc, design
