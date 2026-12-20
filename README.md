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
- **Releases:** the Release workflow (or pushing a `rev*` tag, see [Revisions](#revisions)) attaches the fabrication files to a [GitHub release](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/releases).

The outputs are the schematic (PDF and PNG), a 3D render, Gerber and drill files, a BOM, pick-and-place positions, a STEP model, and the ERC and DRC reports. Gerber, drill, and position files use the board's top-left corner as the origin.

## Revisions

Revisions follow the drawing-revision convention of [ASME Y14.35](https://www.asme.org/codes-standards/find-codes-standards/y14-35-revision-of-engineering-drawings-and-associated-documents), with the bare board and the assembly revised separately. A revision such as **B.1** has two parts:

| Part | Meaning | Changes when | Shown on |
|---|---|---|---|
| Letter (`B`) | Bare PCB revision | Anything in the fabrication files changes: copper, drills, outline, solder mask, paste, or silkscreen. The assembly number restarts at 1. | PCB title block and the `REV` text on the top silkscreen |
| Number (`.1`) | Assembly revision | Only the schematic or BOM changes: part values, part numbers, fitted or not-fitted parts. The bare PCB can be reused. | Schematic title block, release files |

Letters run A, B, C, …, Y, AA, AB, …, skipping I, O, Q, S, X, and Z. Rev A was the original Altium Designer board with micro-USB; the KiCad redesign starts at Rev B.1.

A schematic change that alters connections also changes the PCB, so it needs a new letter.

The revision is stored once, as the `REVISION` and `BOARD_REV` text variables in the KiCad project (**File → Schematic Setup → Project → Text Variables**). The title blocks and silkscreen read these variables, so they never need to be edited by hand.

To make a release, run the [Release workflow](https://github.com/m3y54m/pcb-esp32-s3-wroom-1-breakout-board/actions/workflows/release.yml) from the Actions tab (**Run workflow**):

- **Release type:** `pre-release` creates the next `rev<revision>-rcN` tag (`revB.2-rc1`, `revB.2-rc2`, …); `release` creates `rev<revision>` (`revB.2`).
- **New revision** (optional): for example `B.2` or `C.1`. The workflow updates both text variables and commits the change first. Leave it empty to release the revision already in the project.

The Release workflow pushes the tag and runs the KiCad workflow on it, which builds the outputs and publishes the GitHub release. If the build fails, the tag is deleted again, but a revision change that the workflow already committed stays on the branch. Tags can also be created by hand: set the text variables, commit, then `git tag revB.2 && git push origin revB.2`.

### Pre-releases and releases

A release is final: once `revB.2` exists, any further change needs a new revision (`B.3` or `C.1`). Pre-releases let you order and test boards before committing to a revision:

1. Run a **pre-release** and order prototype boards from its files (`revB.2-rc1`).
2. If testing finds a problem, fix it and run another pre-release (`revB.2-rc2`). The revision stays `B.2`, and the bare PCB may change between pre-releases of the same revision.
3. When the hardware is verified, run a **release** (`revB.2`). GitHub shows it as the latest release; pre-releases are marked as such and never shown as latest.

Pre-release boards and final boards carry the same `REV` letter on the silkscreen, so keep track of which tag each fabrication order was made from.

### Revision checks

On a tag, the KiCad workflow fails if:

- the tag does not match the project revision;
- the revision does not come after the previous release (a new letter must start at `.1`);
- the bare PCB changed since the previous release or pre-release of an earlier revision, but the letter did not change.

It compares the generated Gerber and drill files, so saving the PCB without real changes does not count. Builds that are not tagged are labeled `<revision>-dev`, for example `B.1-dev`.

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
