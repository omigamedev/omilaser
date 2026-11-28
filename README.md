# OmiLaser: a SolidCraft plugin (in development)

Laser cutting and engraving: grid plates, finger-joint boxes and laminated gears cut from sheet, kerf and fit test pieces, engraving jigs, and layouts LightBurn opens with the layers set.

**Nothing to install yet.** OmiLaser is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiLaser issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomilaser) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `laser` | The laser profile (kerf, sheet, LightBurn layers) and test pieces to tune it |
| `plate` | Plates cut from sheet: grid plates, decks, gaskets and templates, with tabs for printed brackets |
| `box` | Finger-joint and tab-and-slot boxes, with T-slot screw joints |
| `gear-plate` | Gears cut from sheet, kerf-compensated, and laminated from layers |
| `engrave-jig` | A jig that holds printed parts for batch engraving, with the artwork placed on each |
| `layout` | Lays flat parts out on a sheet and marks what is cut, scored and engraved |
| `edit` | Reopens the form of any OmiLaser part, to change it |

Its parts are flat bodies of the sheet's thickness, which SolidCraft's flat-pattern export
writes as DXF, with what is cut and what is engraved on separate layers. Its defaults suit a
diode laser. LightBurn projects come from its companion exporter,
[OmiLaser Export](https://github.com/omigamedev/omilaser-export). The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiLaser's code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiLaser's own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omilaser
cd omilaser
./build.sh          # builds omilaser-<version>.zip from core/, once omicore has OmiLaser
```

## License

[MIT](LICENSE).
