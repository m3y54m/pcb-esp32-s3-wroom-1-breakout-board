# ESP32-S3-WROOM-1 Breakout Board

[![KiCad](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/actions/workflows/kicad.yml/badge.svg)](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/actions/workflows/kicad.yml)

A simple breakout board for the ESP32-S3-WROOM-1 module, designed in [KiCad](https://www.kicad.org/). It was originally designed in Altium Designer.
It brings the module's GPIOs, `EN`, and power rails out to two 1×20 2.54 mm pin headers, so you can plug the board into a breadboard.

## Features

- USB-C receptacle (GCT USB4105-GF-A, USB 2.0) with 5.1 kΩ CC pull-downs, so it gets 5 V from standard USB-C sources.
- 500 mA resettable fuse on `VBUS`.
- TLV1117LV33 LDO regulator that converts the 5 V input to 3.3 V for the module.
- Power LED and an RC network on the `EN` (reset) pin.
- Native USB (`GPIO19` / `GPIO20`) connected to the USB-C connector by default. The data lines can instead be routed to header `J2` by swapping 0 Ω resistors (see the note in the schematic).
- Breadboard-friendly: the two headers are 22.86 mm (0.9 in) apart on the standard 2.54 mm grid and mount on the bottom side. The board fits a standard breadboard across the center channel and leaves one free hole next to each pin on both sides.
- 2-layer PCB, 25.51 mm × 50.91 mm.

## Project

The KiCad 10 project is in [`project/`](project):

| File | Contents |
|---|---|
| `esp32-s3-wroom-1-breakout.kicad_pro` | Project settings, net classes, and design rules |
| `esp32-s3-wroom-1-breakout.kicad_sch` | Schematic |
| `esp32-s3-wroom-1-breakout.kicad_pcb` | PCB layout |
| `esp32-s3-wroom-1-breakout.kicad_dru` | Custom design rules |
| `lib/` | Project footprint library (registered in `fp-lib-table`) |

Schematic symbols and 3D models come from the standard KiCad libraries. Most footprints keep the land patterns of the original Altium design. The USB-C connector uses the standard KiCad footprint.

The original Altium Designer files are available in the git history (commit `e5e6a9e` and earlier).

## Generated Files

Generated files are not stored on `master`. The [KiCad workflow](.github/workflows/kicad.yml) builds them with `kicad-cli` on every push and pull request, and fails if ERC or DRC finds errors:

- **Latest `master` build:** published to the [`generated`](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/tree/generated) branch, which is overwritten on every push.
- **Any build:** downloadable as a workflow artifact from the [Actions](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/actions/workflows/kicad.yml) page.
- **Releases:** pushing a `v*` tag attaches the fabrication files to a [GitHub release](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/releases).

The outputs are the schematic (PDF and PNG), a 3D render, Gerber and drill files, a BOM, pick-and-place positions, a STEP model, and the ERC and DRC reports. Gerber, drill, and position files use the board's top-left corner as the origin.

## Schematic

![Schematic](https://raw.githubusercontent.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/generated/schematic.png)

A PDF version is available on the [`generated`](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/blob/generated/schematic.pdf) branch.

## 3D View

![3D render](https://raw.githubusercontent.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/generated/3d-render.png)

## Pictures

> [!NOTE]
> These photos show the first hardware revision, which was designed in Altium Designer. The current design differs from it: it uses a USB-C connector instead of micro-USB, has a reworked component layout around the connector, has no artwork on the bottom silkscreen, and has the pin headers mounted on the bottom side. The current design has not been built yet; see the [3D view](#3d-view) for its appearance.

![Assembled board, first revision (photo 1)](docs/1.jpg)

![Assembled board, first revision (photo 2)](docs/2.jpg)

## Datasheets

- [ESP32-S3-WROOM-1 / WROOM-1U datasheet](docs/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
- [ESP32-S3 SoC datasheet](docs/esp32-s3_datasheet_en.pdf)

## License

See [LICENSE](LICENSE).
