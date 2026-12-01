<h1 align="center">Acrylic cases for ESP32-S3 touch displays and Raspberry Pi 4</h1>

<p align="center"><b>Laser-cut 3 mm acrylic enclosures for the Waveshare ESP32-S3 5-inch and 7B touch displays and a Raspberry Pi 4 Model B.<br>A Python generator writes the SVG parts, DXF cut sheets and 1:1 PDF fit templates.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
  <img src="https://img.shields.io/badge/deps-uv%20locked-DE5FE9?logo=uv&logoColor=white" alt="Dependencies locked with uv">
  <img src="https://img.shields.io/badge/Waveshare-ESP32--S3%20Touch%20LCD%205%20%7C%207B-E7352C" alt="Waveshare ESP32-S3 Touch LCD 5 and 7B">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-4%20Model%20B-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4 Model B">
  <img src="https://img.shields.io/badge/output-SVG%20%7C%20DXF%20%7C%20PDF-2E7D32" alt="Output: SVG, DXF, PDF">
  <img src="https://img.shields.io/badge/previews-Blender-E87D0D?logo=blender&logoColor=white" alt="Blender previews">
</p>

<p align="center"><b>EN</b> | <a href="README.ru.md">RU</a> | <a href="README.ua.md">UA</a> &nbsp;·&nbsp; <a href="#cutting-files">Cutting files</a> &nbsp;·&nbsp; <a href="#quick-start">Quick start</a> &nbsp;·&nbsp; <a href="#before-cutting">Before cutting</a> &nbsp;·&nbsp; <a href="visualization/README.md">3D previews</a> &nbsp;·&nbsp; <a href="docs/instruction-for-cutting-uk.md">Workshop guide (Ukrainian)</a></p>

![Photoreal render of the Waveshare 7B display in an exploded clear acrylic case](visualization/waveshare-7b/waveshare-7b-photoreal.png)

| Waveshare 5-inch | Waveshare 7B with supports, rear view | Raspberry Pi 4 Model B |
| :---: | :---: | :---: |
| <img src="visualization/waveshare-5b/waveshare-5b-photoreal.png" width="260" alt="Photoreal render of the Waveshare 5-inch acrylic case"> | <img src="visualization/waveshare-7b/waveshare-7b-assembled-rear.png" width="260" alt="Assembled Waveshare 7B case with two acrylic supports, rear view"> | <img src="Raspberry/V4/visualization/raspberry-pi-4-photo-board-render.png" width="260" alt="Photoreal render of the exploded Raspberry Pi 4 acrylic case"> |

> [!WARNING]
> These are **prototype** files, not approved for final cutting. Paper-fit the templates against the real modules and calibrate the joint on the fit coupon first. See [Before cutting](#before-cutting).

## Why this project

- **Ready-to-cut files in the repository.** Each case has individual SVG parts and a millimetre DXF sheet. One workshop DXF holds all 22 parts for the three cases.
- **Dimensions from manufacturer data.** Display openings and mount positions come from the Waveshare PDF and STEP files; the Pi 4 board size and mounting holes come from the official Raspberry Pi mechanical drawing.
- **Finger joints and removable fasteners.** Wall tabs enter matching slots in the front and rear plates, and the four corner fasteners stay removable. The display supports slot into the rear plate and are glued.
- **Fit calibration built in.** A separate coupon has slot widths from 3.0 to 3.3 mm, so you can match the real acrylic and laser kerf before cutting a whole case.
- **Paper templates at 1:1.** A4 PDFs with a 50 mm control line let you check the parts against the real hardware before any acrylic is cut.
- **Checked geometry.** The generator stops with an error if a cut leaves its part or a support slot collides with another cut.
- **3D previews.** STL files rotate in the GitHub viewer; Blender projects and colour GLB files show the exploded assembly.

## Supported hardware

| Case | Module | Parts | Outer size |
| --- | --- | ---: | --- |
| Waveshare 5-inch | ESP32-S3-Touch-LCD-5 ([docs](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5)) | 6 panels + 2 supports | 160 × 115 mm plates, 36 mm deep |
| Waveshare 7B | ESP32-S3-Touch-LCD-7B ([docs](https://docs.waveshare.com/ESP32-S3-Touch-LCD-7B)) | 6 panels + 2 supports | 224 × 140 mm plates, 36 mm deep |
| Raspberry Pi 4 | Raspberry Pi 4 Model B, bare board without a HAT | 6 panels | 110 × 86 × 40 mm |

All parts are cut from nominal 3 mm cast acrylic. On the display cases, the metal display body passes through the front opening, and the outer coloured rim rests on the acrylic and attaches with the display's adhesive tape. The two triangular supports hold the display case at 15° from vertical.

The supplied five-inch archive is named `ESP32-S3-Touch-LCD-5_Drawing.zip`, without `B`. The case fit with a 5B module has **not** been physically verified.

## Cutting files

Each display case has eight individual SVG parts, one millimetre-unit DXF sheet, an eight-page A4 PDF with one part per page, and a single-page 1:1 front-plate PDF.

| Case | Files |
| --- | --- |
| Waveshare 5-inch | [Front plate 1:1](output/finger-joint/waveshare-5b/front-panel-1to1.pdf) · [A4 templates](output/finger-joint/waveshare-5b/a4-fit-templates.pdf) · [DXF sheet](output/finger-joint/waveshare-5b/prototype-cut-sheet.dxf) |
| Waveshare 7B | [Front plate 1:1](output/finger-joint/waveshare-7b/front-panel-1to1.pdf) · [A4 templates](output/finger-joint/waveshare-7b/a4-fit-templates.pdf) · [DXF sheet](output/finger-joint/waveshare-7b/prototype-cut-sheet.dxf) |
| 7B and 5-inch together | [Combined DXF sheet, 16 parts](output/finger-joint/waveshare-7b-5b-cut-sheet.dxf) |
| All three cases | [Workshop DXF with Raspberry Pi 4, 22 parts](output/finger-joint/workshop-all-cases.dxf) |
| Joint calibration | [Fit coupon PDF](output/finger-joint/fit-coupon/fit-coupon.pdf) · [Fit coupon DXF](output/finger-joint/fit-coupon/fit-coupon.dxf) |
| Raspberry Pi 4 | [DXF cut sheet](Raspberry/V4/output/prototype-cut-sheet.dxf) · [One-page A4 layout at 1:1](Raspberry/V4/output/a4-cut-layout.pdf) · [A4 templates](Raspberry/V4/output/a4-fit-templates.pdf) · [Fit coupon PDF](Raspberry/V4/output/fit-coupon.pdf) · [Fit coupon DXF](Raspberry/V4/output/fit-coupon.dxf) |

The DXF and SVG files are cutting geometry. The PDFs are paper fit templates. Every part has its own outline on each DXF sheet.

For a workshop order, the [Ukrainian workshop guide](docs/instruction-for-cutting-uk.md) lists one set of parts per case with the matching DXF files.

## Waveshare dimensions

All dimensions are in millimetres. Opening coordinates are measured from the top-left corner of the front plate, viewed from the front.

| Feature | 5-inch | 7B |
| --- | ---: | ---: |
| Front and rear plate | 160 × 115 | 224 × 140 |
| Front opening | 121.7 × 80.6 | 168.3 × 102.8 |
| Opening left, top | 19.15, 17.2 | 27.85, 18.6 |
| Protruding body in the supplied STEP model | 120.7 × 75.8 | 164.0 × 97.0 |
| Outer touch glass | 127.7 × 87.45 | 192.96 × 110.76 |
| Minimum nominal glass overlap around opening | 3.0 | 3.98 |
| Assembled outer depth | 36 | 36 |
| Support base length | 152 | 188 |
| Support slot center X from left edge | 16, 144 | 26, 198 |
| Support slot center Y from bottom edge | 20, 42 | 20, 42 |

The 7B dimensional drawing calls out 97.60 mm across its backing; the prototype opening accounts for this larger value and the body offset.

The panel sizes, opening clearances, wall depth and corner fastener positions are design choices. The display dimensions and mount positions were derived from the manufacturer's PDF and STEP files supplied for this project.

### Joints and supports

- The walls have 12 × 3 mm tabs.
- The front and rear plates each have ten nominal 12.1 × 3.1 mm wall slots.
- The rear plate has four more 3.1 × 12.1 mm through slots, two per support.
- Each triangular support has two 12 mm tabs that enter the rear plate by 3 mm for gluing.
- The fit coupon has four slot widths, from 3.0 to 3.3 mm in 0.1 mm steps.

## Quick start

Requirements: [uv](https://docs.astral.sh/uv/). It installs Python 3.13 and the locked dependencies (`ezdxf`, `reportlab`).

```sh
git clone https://github.com/shaposhnikoff/esp32-s3-5-7-box-cases.git
cd esp32-s3-5-7-box-cases

# Raspberry Pi 4 case (its own uv project)
(cd Raspberry/V4 && uv sync --locked && uv run python generate.py)

# Waveshare cases, fit coupon and the combined sheets
uv sync --locked
uv run python generate.py
```

Run the Raspberry Pi generator first when you change its geometry: the root `generate.py` copies the cuts from `Raspberry/V4/output/prototype-cut-sheet.dxf` into `workshop-all-cases.dxf`.

The generated files are committed, so you only need to run the generators after changing the geometry.

## Configuration

The geometry is set by constants at the top of each generator. Edit them and regenerate.

| Setting | File | Default | What it does |
| --- | --- | --- | --- |
| `SLOT_CLEARANCE` | `generate.py` | `0.1` | Extra width of the slots in the Waveshare plates, in mm. Set it from the fit coupon result. |
| `CASES` | `generate.py` | 7B and 5-inch | Plate size, wall depth, display opening, mount holes and support shape for each display case. |
| `ACRYLIC_THICKNESS`, `TAB_LENGTH` | `generate.py` | `3.0`, `12.0` | Sheet thickness and tab length for the display cases. |
| `SUPPORT_TAB_HEIGHTS`, `CASE_TILT` | `generate.py` | `(20, 42)`, 15° | Support tab positions and the display tilt. |
| `SLOT_EXTRA` | `Raspberry/V4/generate.py` | `0.1` | Extra slot width for the Pi 4 case. Set it from the cutter's kerf. |
| `CASE_WIDTH`, `CASE_HEIGHT`, `CASE_DEPTH` | `Raspberry/V4/generate.py` | `110`, `86`, `40` | Outer size of the Pi 4 case. |

## Before cutting

The files are **not approved for final cutting**. The physical fit has not been tested yet.

1. Print the PDF templates at **100% / Actual size**, with page fitting disabled. Check the 50 mm control line with a ruler.
2. Check the paper front and rear templates against both physical display modules: the adhesive rim, mount holes and orientation.
3. Cut only the fit coupon from the actual acrylic. Try the tab in each slot without forcing or cracking it, then set `SLOT_CLEARANCE` (or `SLOT_EXTRA` for the Pi case) and regenerate.
4. Dry-fit the enclosure before applying tape. Do not load the touch glass through the rear fasteners.

Still unverified on the display cases: USB and power openings, board spacer heights, actual acrylic thickness, laser kerf and physical assembly fit. The side walls currently have no connector openings.

## Raspberry Pi 4 Model B

The [Raspberry/V4](Raspberry/V4/README.md) prototype is a six-part flat-pack case for one bare Pi 4. The top has an open service window (84 × 58 mm) over GPIO, camera CSI, display DSI and the other contacts, and the side walls have openings for power, micro-HDMI, AV, USB, Ethernet and microSD. The board sits on four 8 mm M2.5 insulating spacers; four removable M3 screws hold the case at the corners.

Its README has the full layout table, the manufacturer references and a six-step fit-check list for the board, plugs and cables.

## 3D previews

| Case | Links |
| --- | --- |
| Waveshare 5-inch | [Rotate STL on GitHub](visualization/waveshare-5b/waveshare-5b-acrylic-showcase.stl) · [Renders, Blender projects and colour GLB](visualization/README.md#waveshare-5-inch) |
| Waveshare 7B | [Rotate STL on GitHub](visualization/waveshare-7b/waveshare-7b-acrylic-showcase.stl) · [Renders, Blender projects and colour GLB](visualization/README.md#waveshare-7b) |
| Raspberry Pi 4 | [Rotate STL on GitHub](Raspberry/V4/visualization/raspberry-pi-4-acrylic-showcase.stl) · [Renders, Blender project and colour GLB](Raspberry/V4/visualization/README.md) |

The Blender projects show each module with its acrylic panels in an exploded view. The photoreal versions use Cycles to show refraction and cut edges.

## How it works

1. Manufacturer PDFs and STEP models give the glass, protruding body and mount coordinates.
2. The generator builds the six panels with wall tabs, matching face slots and the display opening, then adds the two supports and their rear slots.
3. It checks that every cut stays inside its part and that the support slots clear the existing cuts. If not, it stops with an error.
4. It writes the SVG parts, the per-case and combined DXF sheets in millimetres, the A4 templates at 1:1 and the fit coupon. The workshop sheet also gets the Raspberry Pi cuts.
5. Paper fit, coupon calibration and measurements on the real hardware feed back into the constants before a final cut.

Flow diagrams: [Waveshare cases](docs/diagrams/acrylic-case-generation-flow.md) · [Raspberry Pi 4 case](Raspberry/V4/docs/diagrams/raspberry-pi-case-generation-flow.md).

## Project layout

```text
.
├── generate.py                     # Waveshare cases, fit coupon, combined and workshop DXF
├── pyproject.toml, uv.lock         # Python 3.13 project, locked with uv
├── output/finger-joint/
│   ├── waveshare-5b/               # 8 SVG parts, DXF sheet, A4 templates, 1:1 front plate
│   ├── waveshare-7b/               # same set for the 7B
│   ├── fit-coupon/                 # slot and tab gauges (SVG, DXF, PDF)
│   ├── waveshare-7b-5b-cut-sheet.dxf
│   └── workshop-all-cases.dxf      # all 22 parts for the three cases
├── visualization/                  # Blender projects, GLB, STL and renders of the display cases
├── docs/
│   ├── instruction-for-cutting-uk.md
│   └── diagrams/                   # generation flow (Mermaid)
└── Raspberry/V4/                   # separate uv project for the Pi 4 case
    ├── generate.py
    ├── output/                     # SVG parts, DXF sheets, A4 PDFs, fit coupon
    ├── visualization/              # Blender project, GLB, STL, renders
    └── docs/diagrams/
```

## Testing

There is no automated test suite. Each generator validates its geometry on every run and raises an error when a cut falls outside its part or a support slot collides with another cut, so a clean run is the basic check. The Raspberry Pi project also has `ruff` as a dev dependency:

```sh
cd Raspberry/V4 && uv run ruff check .
```

The real check is physical: the paper templates, the fit coupon and a dry fit, as described in [Before cutting](#before-cutting).

## License

The repository has no license file yet. Until one is added, ask the author before reusing the generators or cutting files.

Third-party parts:

- The detailed Raspberry Pi 4 board model in the 3D showcase comes from [Raspberry-Pi-Web-Showcase](https://github.com/butaraul/Raspberry-Pi-Web-Showcase) by Raul, under the [MIT license](Raspberry/V4/visualization/BOARD-MODEL-LICENSE.txt).
- The photoreal Pi 4 render uses [Raspberry Pi 4 Model B - Top.jpg](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_4_Model_B_-_Top.jpg) by Laserlicht via Wikimedia Commons and is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
