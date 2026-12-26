# Analogizer support — World Rally 2

Analog video and original-controller (SNAC) support for this Pocket port through the
[Analogizer](https://github.com/RndMnkIII/Analogizer/wiki) adapter, by
[RndMnkIII](https://x.com/RndMnkIII). The adapter itself (setup, revisions, configuration) is documented in the
[Analogizer wiki](https://github.com/RndMnkIII/Analogizer/wiki).

This is a change to the Pocket wrapper only. The World Rally 2 board logic (`rtl/`) is untouched.

**Status: not tried on hardware. It is built in GitHub Actions only (Quartus Prime Lite 21.1); the first compile decides whether it fits and meets timing, and the workflow does not package a bitstream that misses it.**

## Before you use it

- **Remove any game cartridge from the Pocket.** This build powers the cartridge port and drives it for the
  Analogizer (`cartridge_adapter: 0`), even when `analogizer.bin` is absent.
- Settings are read from `Assets/analogizer/common/analogizer.bin` (created with the Analogizer Toolbox / Configurator).
  Without the file the defaults apply: RGBS output and no SNAC controller.
- The release is a separate core, `RndMnkIII.World Rally 2_Analogizer`, and installs next to the original one. The ROMs
  stay in `Assets/wrally2/common/` and are shared by both.

## Video

The board's native raster is 384 × 240 visible inside 512 × 264 total, at an 8 MHz pixel rate:
**15.625 kHz horizontal, 59.19 Hz vertical**.

| Output | Notes |
|---|---|
| RGBS, RGsB, YPbPr | 15 kHz, native timing |
| Y/C (S-Video / composite), NTSC and PAL | Subcarrier generated from the 48 MHz core clock |
| Scandoubler (31 kHz) | No filter, scanlines 25 / 50 / 75 %, or HQ2x |

- The analog picture is taken before the Pocket-only menu blackout, so the diagnostic overlay and colour bars
  show on the CRT too. The picture freezes while the Pocket menu pauses the game.
- The Pocket's display options act on the Pocket/Dock image only.
- The Pocket screen can be blanked from the Analogizer configuration.
- The core draws the one-screen game, as on the Pocket: the arcade's second monitor is not output.

## YPbPr 480i / 480p (NTSC scan) - branch `ypbpr-480`, not tested on hardware

With `analogizer.bin` set to **YPbPr**, the core menu has two more settings:

| Setting | Values |
|---|---|
| Analog YPbPr | 240p (default), 480i, 480p |
| YPbPr 480 rate | Native (default), NTSC 59.94 |

* **480i / 480p** are built from the game's own raster with a ring of 8 lines (no frame buffer,
  under 8 lines of delay). The output is locked to the game's frame: 525 lines per game frame
  (480p) or 525 half lines (480i), with SOG composite sync on Y. In 480i both fields carry the same
  picture; in 480p every line is shown twice. The picture is as wide as the 240p one.
* **Native** rate leaves the game untouched: 59.19 Hz, line rate 15.54 kHz in 480i. That is 1.3 % under NTSC; most CRTs accept it, strict digital displays may not.
* **NTSC 59.94** retunes the PLL (only its fractional part), so everything moves together by
  **+1.27 %**: CPU, sound (about 22 cents higher) and game speed all rise by that much; 48 MHz becomes 48.61 MHz. It applies only while YPbPr 480i/480p is selected.

The Pocket screen and every other analog video type are unaffected. To support the retune the core
PLL is now fractional and reconfigurable (integer before), at either rate.

## SNAC controllers

DB15, NES, SNES, PC Engine (2 and 6 button, multitap), PlayStation (digital and analog) and N64 (type `0x15`, on the
N64 SNAC board). A SNAC pad assigned to a player replaces the Pocket controls for that player. World Rally 2 here has
two players: use the assignment **SNAC P1/P2 → P1/P2** for two pads, or **SNAC P1 → P1** for one. A third or fourth N64
pad is not read.

| Function | Pocket | N64 pad | PlayStation pad |
|---|---|---|---|
| Steer | D-pad | D-pad or stick | D-pad or either analog stick |
| Accelerate | A | A | ○ |
| Insert coin | Select | Z | Select |
| Start | Start | Start | Start |

The other buttons (B, N64 C buttons, L, R; PlayStation ✕ L1/L2/R1/R2 and △ □) do nothing in this game: the game runs in joystick mode, which ignores the gear button.
The board has no analog steering (the game runs in joystick mode), so a SNAC analog stick steers as a D-pad: the N64
stick counts as left or right past about 40 % of its travel, the PlayStation left stick past half of it.

## Source changes

| File | Change |
|---|---|
| `pocket/src/fpga/analogizer/` (new) | Analogizer layer: wrapper (`analogizer_layer.sv`), openFPGA_Pocket_Analogizer v1.4 RTL, N64 and PlayStation readers, `.qip`, `.sdc`, Verilator benches (`sim/`) |
| `pocket/src/fpga/core/core_top.v` | Cartridge port driven by the layer; video tap before the Pocket blackout; SNAC merged into the controller words; settings read-back on the bridge; Pocket-screen blanking |
| `pocket/src/fpga/core/pocket_video.sv` | New `blank` input (the Analogizer's "blank the Pocket screen"); tied low, the module behaves as before |
| `pocket/src/fpga/ap_core.qsf` | Adds `analogizer/analogizer.qip` |
| `pocket/dist/Cores/frazilpop.World Rally 2/core.json` | Platform id `analogizer`, `cartridge_adapter` 0 |
| `pocket/dist/Cores/frazilpop.World Rally 2/data.json` | Data slot 10, `analogizer.bin` at `0xF7000000` |
| `pocket/build.sh` | In CI (`CI=true`) it uses the runner's Docker (no Colima, no `$HOME` rule); `QUARTUS_IMAGE` replaces the image |
| `pocket/lint/` | The layer's files are listed or waived |
| `.github/workflows/analogizer-*.yml`, `tools/analogizer_ci/` (new) | CI build, timing gate and packaging (below) |

The layer comes from the author's other Analogizer cores (module names unchanged). Settings for this board:
48 MHz pixel-clock domain, 384 pixels per line for the scandoubler, Y/C subcarrier constants for 48 MHz, two N64
ports, no light gun.

## Build and release (GitHub Actions only)

Nothing is compiled locally.

- **Analogizer build** (`analogizer-build.yml`, on every push to `analogizer` and on demand): Verilator benches of the
  layer and the N64 / SNAC readers; `tools/bootstrap.sh --no-mame` (the revisions in `deps.lock` are checked); the
  jt8051 microcode; Quartus Prime Lite 21.1 in the `raetro/quartus:21.1` container through `pocket/build.sh`; a timing
  gate (every slack must be ≥ 0, from `ap_core.sta.summary`; on failure the worst paths are shown and nothing is
  packaged); the ZIP made by `tools/analogizer_ci/package_core.py` and checked with `openfpga-validator@0.7.0`.
  Inputs of a manual run: fitter seed and container image. Artifacts only.
- **Analogizer release** (`analogizer-release.yml`, on a tag like `v1.0.0-analogizer.1`): publishes a pre-release with
  the package made from the tagged tree and the bitstream of the last successful build. It stops if the FPGA sources of
  the tag differ from those that build compiled.
- The package keeps the original core's version and sets `date_release` to the day the build was made. The core
  identity (author `RndMnkIII`, shortname suffix `_Analogizer`, icon) is set only in `package_core.py`; `--keep-id`
  makes a drop-in replacement of the original core instead.
