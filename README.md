# Azimuth

A handheld offline navigation device: a digital compass with GNSS, built around an ESP32-S3. It works without a phone or a network connection. It uses a tilt-compensated heading from a magnetometer and IMU, a position from GNSS, and a low-power Sharp memory LCD. You control it with a rotary encoder and buttons.

![Azimuth 3D render](docs/images/Azimuth.png)

| Top | Bottom |
|---|---|
| ![Top render](docs/images/Top_Azimuth.png) | ![Bottom render](docs/images/Bottom_Azimuth.png) |

## Hardware

| Function | Part |
|---|---|
| MCU / Wi-Fi / BLE | Espressif **ESP32-S3-MINI-1U** (external antenna, W.FL / MHF III) |
| Magnetometer | MEMSIC **MMC5983MA** |
| IMU | Bosch **BMI270** |
| GNSS | u-blox **MAX-M10S**, active patch antenna on U.FL |
| Display | Sharp **LS013B7DH03** 1.28" 128×128 memory LCD, on a 10-pin FFC (Hirose FH12) |
| Storage | microSD (Hirose DM3AT) |
| Input | Bourns **PEC11R** rotary encoder, 5 tactile switches |
| Power | 1S LiPo, **LTC4054** charger, **TPS63001** buck-boost to 3.3 V, **LTC2954** push-button on/off |
| USB | USB-C (Amphenol 12401826E412A) for charging and programming, ESD-protected (USBLC6-2SC6) |
| Debug | 1.27 mm JTAG header |

## Board

- 48.0 × 64.0 mm, 3 mm corner radius
- 4 layers: signal + GND / 3.3 V plane / solid GND plane / signal + GND, 1.6 mm thick
- Impedance stackup **JLC04161H-3313**: 50 Ω GNSS RF trace, 90 Ω USB pair
- ENIG finish, 0.10 / 0.10 mm minimum track and space, 0.20 mm minimum via drill
- Via-in-pad under the LGA parts, so order the vias **epoxy filled and capped**
- Display, encoder, three buttons and the LED on the front; everything else on the back

<img src="docs/images/PCB_editor_view.png" alt="Routed board in the KiCad PCB editor" width="480" />

## Repository layout

```
Azimuth.kicad_pro / .kicad_sch / .kicad_pcb / .kicad_dru   KiCad 10 project (rev 1)
sym-lib-table, fp-lib-table                                project library tables
lib/
  Azimuth.kicad_sym    custom symbols used by the schematic
  Azimuth.pretty/      custom footprints, taken from the routed board
  3dmodels/            vendor 3D models (see lib/3dmodels/README.md)
fabrication/rev1_2026-12-13/
  gerbers/             Gerber X2 + Excellon drill files
  Azimuth_rev1_gerbers_2026-12-13.zip
  reports/             BOM, pick-and-place positions, drill and DRC reports
  PCB_ORDER_GUIDE.md   every JLCPCB order option, explained
  MANIFEST.sha256
docs/
  Azimuth_schematic.pdf
  BOM.md               DigiKey parts list with part numbers
  NETCLASSES.md        net classes, routing rules and the reasoning behind them
  SCHEMATIC_REVIEW.md  connection review against the datasheets
  datasheets.md        links to the official datasheets
  images/              3D renders of the board
```

## Opening the project

You need **KiCad 10**. Open `Azimuth.kicad_pro`. Every custom symbol, footprint and 3D model is inside the repo, and the project library tables point at them through `${KIPRJMOD}`. Nothing outside the repo is needed apart from KiCad's standard libraries.

If you only want to look, see `docs/Azimuth_schematic.pdf` and the renders above.

## Ordering boards

Upload `fabrication/rev1_2026-12-13/Azimuth_rev1_gerbers_2026-12-13.zip`, then follow [PCB_ORDER_GUIDE.md](fabrication/rev1_2026-12-13/PCB_ORDER_GUIDE.md). It covers the stackup, ENIG, filled vias and the stencil. Parts come from [docs/BOM.md](docs/BOM.md). The MAX-M10S is easier to get from LCSC (C4153167) than from DigiKey.

## Status

Rev 1. The fabrication files are dated 2026-12-13. ERC shows 6 `pin_to_pin` warnings and no errors. DRC shows 0 unconnected pads and 194 violations: mostly silkscreen overlaps and courtyard warnings, plus 4 starved thermals and 4 diff-pair gap notes (full list in `fabrication/rev1_2026-12-13/reports/drc.rpt`). Firmware isn't in this repository yet.

## License

**Source-available, all rights reserved.** You may read and study these files. You may not copy, modify, manufacture or redistribute the design without written permission. See [LICENSE](LICENSE). Third-party 3D models and datasheets stay under their owners' terms.
