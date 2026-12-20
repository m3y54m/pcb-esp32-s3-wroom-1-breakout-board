# ESP32-S3-WROOM-1 Breakout Board

This is a very basic breakout board for ESP32-S3-WROOM-1 module designed in [KiCad](https://www.kicad.org/) (originally designed in Altium Designer).
It connects all module pins to 2.54mm pin headers in order to be able to put it on a breadboard.
There is a 3.3V regulator on the board to convert 5V input voltage to 3.3V which is fed to the module.

## Project

The KiCad 10 project is in [`project/`](project):

| File | Contents |
|---|---|
| `ESP32-S3-WROOM-1-BREAKOUT.kicad_pro` | Project, net classes and design rules |
| `ESP32-S3-WROOM-1-BREAKOUT.kicad_sch` | Schematic |
| `ESP32-S3-WROOM-1-BREAKOUT.kicad_pcb` | PCB layout (2 layers, 25.51 mm × 50.91 mm) |
| `ESP32-S3-WROOM-1-BREAKOUT.kicad_dru` | Custom design rules |
| `lib/` | Project footprint library and 3D models (registered in `fp-lib-table`) |

Schematic symbols come from the standard KiCad libraries. The footprints keep the exact land patterns of the original Altium design.

The original Altium Designer files are available in the git history (before the KiCad migration).

## Schematics

![Schematic](docs/ESP32-S3-WROOM-1-BREAKOUT.png)

## 3D View

![3D render](docs/3d-render.png)

## Pictures

![1](docs/1.jpg)

![2](docs/2.jpg)
