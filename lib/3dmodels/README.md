# 3D models

Bundled so the 3D viewer shows every part. The board refers to them as `${KIPRJMOD}/lib/3dmodels/<file>`. Parts that use KiCad's standard footprints load their models from the KiCad 10 install (`${KICAD10_3DMODEL_DIR}`) instead.

These files were **not made for this project**. They come from the manufacturers or from component-model services, and their original terms of use still apply. This repository's LICENSE doesn't cover them.

| File | Part | Source |
|---|---|---|
| `BMI270_BOS.step` | Bosch BMI270 (U6) | Ultra Librarian |
| `MMC5983MA_MEM.step` | MEMSIC MMC5983MA (U5) | Ultra Librarian |
| `S_5_ADI.step` | ADI LTC4054ES5-4.2 (U9) | Ultra Librarian |
| `TSOT-23_TS8_LIT.step` | ADI LTC2954ITS8-1 (U8) | Ultra Librarian |
| `IND_LQG15HNR10J02_MUR.step` | Murata LQG15HS27NJ02D (L3) | Ultra Librarian |
| `RVZ0014A.stp` | TI TPD6E05U06RVZR (U3), package RVZ0014A | Texas Instruments |
| `MAX-M10S-00B.step` | u-blox MAX-M10S-00B (U7) | SnapEDA |
| `c-1546551-2-b-3d.stp` | TE Connectivity 1546551-2 terminal block (J6) | TE Connectivity |
| `fh12-10s-0_5sh_55_.stl` | Hirose FH12-10S-0.5SH(55) FPC connector (J3) | Hirose, via TraceParts |

The rotary encoder (U4) and USB-C receptacle (J1) footprints have no 3D model.
