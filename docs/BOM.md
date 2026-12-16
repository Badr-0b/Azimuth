# COMPASS ESP32-S3: DigiKey parts list with checked links

Checked live on digikey.com on 2026-12-04 (store currency USD). Stock, DigiKey part numbers and prices come from each product page at the time of the check. Stock and prices change daily.

## Review against the board (2026-12-04)

Checked against the board file, the footprints and the datasheets.

**Must change before ordering**
1. **Wi-Fi/BT antenna: the Molex 1461530100 will not fit.** It has a U.FL (MHF I) plug. Section 10.2 of the ESP32-S3-MINI-1U datasheet (v1.7) says the module uses the *third generation* connector, which is compatible with **Hirose W.FL, I-PEX MHF III and Amphenol AMC**, not U.FL. The Taoglas FXP73 alternative has the same problem. Buy instead a 2.4 GHz antenna whose plug is **W.FL / MHF III / MHF3**, or an MHF III-to-U.FL adapter cable together with any U.FL antenna.
2. **U7 MAX-M10S-00B: don't wait 20 weeks for DigiKey.** The fab's parts stock has **212 pieces of MAX-M10S-00B** (live check 2026-12-04), at about $10.78. Buy it there with the PCB order. Do not use MAX-M10S-00B-01 unless its datasheet is checked first.

**Checked and fine**
- Every reference on the board is covered: C1-C28 (C5 and C6 DNP), R1-R28, D1-D2, J1-J6, L2-L3, Q1, SW1-SW5, U1-U10. Nothing is missing and nothing is extra.
- The resistor substitutes (Stackpole RMCF) have the same values, the same package sizes and 1 % tolerance.
- J2 Samtec FTS-106-01-L-S: the J2 footprint has 0.65 mm drills on a 1.27 mm pitch, which suits FTS's 0.41 mm square tails (about 0.58 mm across the diagonal).
- L2 Bourns SRN4018-2R2M: the same 4x4 mm body as the FNR4020 the pads were drawn for, so the terminals land on the existing pads.
- GNSS antenna Abracon AANI-AP-0200-1: active, U.FL (MHF I), which matches J5 (Hirose U.FL-R-SMT-1). It runs from 1.8 V, so the 3.3 V bias through VCC_RF works.
- Battery Adafruit 258 (1200 mAh): the 606 mA charge current is about 0.5C, which is fine. Adafruit's LiPo cells include a protection circuit; confirm on the product page as noted. J6 pin 2 = battery +, pin 1 = GND.
- The total of $80.94 adds up correctly.

---

**Price rule:** "Unit price" is the DigiKey price tier for the buy quantity (for example, the 100 nF capacitor drops to the 10-piece tier at 15 pieces). "Ext" = Qty x Unit price. Shipping, tariffs and VAT are not included.

**Packaging rule:** every on-board part is Cut Tape (CT), Tube, Tray or Bulk with a minimum order of 1. No Tape & Reel and no marketplace-only listings.

---

## Summary of changes from the first BOM draft

| Ref(s) | Original suggestion | What I found | Change |
|---|---|---|---|
| U7 | MAX-M10S-00B | **0 in stock.** Standard lead time 20 weeks. Backorder is allowed. A DigiKey search for MAX-M10S-00B-01 returns only the MAX-M10S-00B listing | No change. See "U7 options" below |
| R1, R2, R3 | Yageo RC0402JR-070RL (0 ohm 0402) | 0 in stock | Stackpole **RMCF0402ZT0R00** (0 ohm, 0402, 3,464,686 in stock) |
| R11, R12 | Yageo RC0603FR-072K2L | 0 in stock | Stackpole **RMCF0603FT2K20** (2.2 k, 1 %, 0603) |
| R16, R17, R18 | Yageo RC0603FR-0747KL | 0 in stock | Stackpole **RMCF0603FT47K0** (47 k, 1 %, 0603) |
| R24, R26, R28 | Yageo RC0603FR-07100KL | 0 in stock ("In-Stock: 0" on the page) | Stackpole **RMCF0603FT100K** (100 k, 1 %, 0603) |
| J2 | Not chosen | Samtec FTS-106-01-F-S is 0 in stock with a 3,420-piece minimum | Samtec **FTS-106-01-L-S** (1.27 mm, 1x6, single row, through-hole, vertical, male, 1,114 in stock) |
| GNSS antenna | Quectel YCGO011AA | 0 in stock | Abracon **AANI-AP-0200-1** (active GNSS, U.FL/MHF1, 100 mm cable, 741 in stock) |

All resistor substitutes keep the same value, the same package size and 1 % tolerance (0 ohm is a jumper).

---

## 1. ICs and modules

| Ref | Qty | MPN | Manufacturer | DigiKey PN | Pack | Stock | Unit price | Ext | Link |
|---|---|---|---|---|---|---|---|---|---|
| U2 | 1 | ESP32-S3-MINI-1U-N8 | Espressif Systems | 1965-ESP32-S3-MINI-1U-N8CT-ND | CT | 414 | $5.43 | $5.43 | https://www.digikey.com/en/products/detail/espressif-systems/ESP32-S3-MINI-1U-N8/17728863 |
| U7 | 1 | MAX-M10S-00B | u-blox | 672-MAX-M10S-00BCT-ND | CT | **0** (backorder, 20 wk std lead) | $11.15 | $11.15 | https://www.digikey.com/en/products/detail/u-blox/MAX-M10S-00B/15712906 |
| U1 | 1 | TPS63001DRCR | Texas Instruments | 296-19643-1-ND | CT | 8,717 | $2.90 | $2.90 | https://www.digikey.com/en/products/detail/texas-instruments/TPS63001DRCR/1016476 |
| U5 | 1 | MMC5983MA | Memsic Inc. | 1267-MMC5983MACT-ND | CT | 75,809 | $3.32 | $3.32 | https://www.digikey.com/en/products/detail/memsic-inc/MMC5983MA/10452795 |
| U6 | 1 | BMI270 | Bosch Sensortec | 828-1091-1-ND | CT | 109,243 | $4.48 | $4.48 | https://www.digikey.com/en/products/detail/bosch-sensortec/BMI270/9974486 |
| U8 | 1 | LTC2954ITS8-1#TRMPBF | Analog Devices | 505-LTC2954ITS8-1#TRMPBFCT-ND | CT | 3,788 | $7.83 | $7.83 | https://www.digikey.com/en/products/detail/analog-devices-inc/LTC2954ITS8-1-TRMPBF/1232659 |
| U9 | 1 | LTC4054ES5-4.2#TRMPBF | Analog Devices | 505-LTC4054ES5-4.2#TRMPBFCT-ND | CT | 2,938 | $5.92 | $5.92 | https://www.digikey.com/en/products/detail/analog-devices-inc/LTC4054ES5-4-2-TRMPBF/962576 |
| U3 | 1 | TPD6E05U06RVZR | Texas Instruments | 296-39349-1-ND | CT | 58,426 | $1.81 | $1.81 | https://www.digikey.com/en/products/detail/texas-instruments/TPD6E05U06RVZR/4307639 |
| U10 | 2 | USBLC6-2SC6 | STMicroelectronics | 497-5235-1-ND | CT | 125,711 | $0.54 | $1.08 | https://www.digikey.com/en/products/detail/stmicroelectronics/USBLC6-2SC6/1040559 |
| Q1 | 2 | AO3401A | Alpha & Omega Semiconductor | 785-1001-1-ND | CT | 433,381 | $0.52 | $1.04 | https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3401A/1855773 |
| D2 | 2 | B5819W-TP | MCC | B5819W-TPMSCT-ND | CT | 111,105 | $0.28 | $0.56 | https://www.digikey.com/en/products/detail/mcc-micro-commercial-components/B5819W-TP/3774959 |
| D1 | 3 | LTST-C191KRKT | Lite-On | 160-1447-1-ND | CT | 1,208,391 | $0.15 | $0.45 | https://www.digikey.com/en/products/detail/liteon/LTST-C191KRKT/386837 |

Package checks on the product pages: U1 10-VSON (3x3), U5 16-LGA (3x3), U6 14-LGA (2.5x3), U8 TSOT-23-8, U9 TSOT-23-5, U3 14-USON (3.5x1.35), U10 SOT-23-6, Q1 SOT-23-3, D2 SOD-123, D1 0603. U8 is the **-1** version.

### U7 options (0 stock at DigiKey)

1. **Backorder at DigiKey.** The page allows backorder and shows a 20-week standard lead time. DigiKey gives the real ship date at checkout.
2. **Buy U7 from the PCB fab's parts stock.** The previous session reported about 217 pieces there. I cannot confirm that number from DigiKey; check it on the fab's parts page before you order the PCB. If the fab sells loose parts with the board order, this is the fastest path.
3. **Split the order.** Order everything else from DigiKey now and get U7 separately, so one missing part does not hold the whole build.
4. **Check other distributors** (for example Arrow, Farnell, LCSC) for MAX-M10S-00B. The previous session reported 0 at Mouser; I did not check other sites in this session.

---

## 2. Connectors, switches, encoder

| Ref | Qty | MPN | Manufacturer | DigiKey PN | Pack | Stock | Unit price | Ext | Link |
|---|---|---|---|---|---|---|---|---|---|
| J1 | 2 | 12401826E412A | Amphenol ICC | 12401826E412ACT-ND | CT | 71,443 | $2.26 | $4.52 | https://www.digikey.com/en/products/detail/amphenol-cs-commercial-products/12401826E412A/8509551 |
| J3 | 1 | FH12-10S-0.5SH(55) | Hirose | HFJ110CT-ND | CT | 13,784 | $1.85 | $1.85 | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/FH12-10S-0-5SH-55/1110314 |
| J4 | 1 | DM3AT-SF-PEJM5 | Hirose | HR1964CT-ND | CT | 56,292 | $3.55 | $3.55 | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/DM3AT-SF-PEJM5/2533565 |
| J5 | 2 | U.FL-R-SMT-1(10) | Hirose | H11891CT-ND | CT | 439,382 | $1.67 | $3.34 | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/U-FL-R-SMT-1-10/2391570 |
| J6 | 1 | 1546551-2 | TE Connectivity | A112368-ND | Bulk | 1,420 | $2.10 | $2.10 | https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1546551-2/2221614 |
| J2 | 1 | FTS-106-01-L-S | Samtec | FTS-106-01-L-S-ND | Tube | 1,114 | $1.23 | $1.23 | https://www.digikey.com/en/products/detail/samtec-inc/FTS-106-01-L-S/6692061 |
| U4 | 1 | PEC11R-4215F-S0024 | Bourns | PEC11R-4215F-S0024-ND | Tray | 10,670 | $2.95 | $2.95 | https://www.digikey.com/en/products/detail/bourns-inc/PEC11R-4215F-S0024/4499665 |
| SW1-SW5 | 6 | PTS645SM43SMTR92 LFS | Littelfuse/C&K | CKN9112CT-ND | CT | 119,371 | $0.36 | $2.16 | https://www.digikey.com/en/products/detail/littelfuse-c-k/PTS645SM43SMTR92-LFS/1146840 |

J2 attributes on the page: 1.27 mm (0.050") pitch, 6 positions, 1 row, through-hole, male pin, gold mating finish, description "CONN HEADER VERT 6POS 1.27MM". Before you order, compare the FTS pin size in the Samtec datasheet with the drill size of the J2 footprint in KiCad.

---

## 3. Inductors

| Ref | Qty | MPN | Manufacturer | DigiKey PN | Pack | Stock | Unit price | Ext | Link |
|---|---|---|---|---|---|---|---|---|---|
| L2 | 2 | SRN4018-2R2M | Bourns | SRN4018-2R2MCT-ND | CT | 58,279 | $0.40 | $0.80 | https://www.digikey.com/en/products/detail/bourns-inc/SRN4018-2R2M/3821619 |
| L3 | 3 | LQG15HS27NJ02D | Murata | 490-2628-1-ND | CT | 177,666 | $0.10 | $0.30 | https://www.digikey.com/en/products/detail/murata-electronics/LQG15HS27NJ02D/662877 |

Page attributes: L2 is 2.2 uH, +/-20 %, Isat 3 A, DCR 44 mOhm max, 4.00 x 4.00 mm. L3 is 27 nH, +/-5 %, 0402.

---

## 4. Capacitors (MLCC)

| Ref(s) | Qty | Value / rating on page | MPN | Manufacturer | DigiKey PN | Stock | Unit price | Ext | Link |
|---|---|---|---|---|---|---|---|---|---|
| C1, C9, C10 | 5 | 22 uF, 16 V, X5R, 0805 | EMK212BBJ226MG-T | Taiyo Yuden | 587-3239-1-ND | 845 | $0.53 | $2.65 | https://www.digikey.com/en/products/detail/taiyo-yuden/EMK212BBJ226MG-T/3660080 |
| C7, C12, C17, C22, C24 | 8 | 10 uF, 25 V, X5R, 0805 | GRM21BR61E106KA73L | Murata | 490-5523-1-ND | 2,257,190 | $0.17 | $1.36 | https://www.digikey.com/en/products/detail/murata-electronics/GRM21BR61E106KA73L/2334874 |
| C4, C11, C21, C26, C27 | 8 | 1 uF, 25 V, X5R, 0603 | CC0603KRX5R8BB105 | Yageo | 311-1445-1-ND | 658,737 | $0.21 | $1.68 | https://www.digikey.com/en/products/detail/yageo/CC0603KRX5R8BB105/2833610 |
| C2, C3, C8, C13, C14, C16, C20, C25, C28 | 15 | 100 nF, 50 V, X7R, 0603 | CC0603KRX7R9BB104 | Yageo | 311-1344-1-ND | 2,396,705 | $0.08 | $1.20 | https://www.digikey.com/en/products/detail/yageo/CC0603KRX7R9BB104/2103082 |
| C23 | 3 | 470 nF, 25 V, X7R, 0603 | CL10B474KA8NNNC | Samsung | 1276-2083-1-ND | 58,378 | $0.15 | $0.45 | https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B474KA8NNNC/3887741 |
| C15, C18, C19 | 6 | 10 nF, 50 V, X7R, 0402 | CL05B103KB5NNNC | Samsung | 1276-1028-1-ND | 3,150,517 | $0.10 | $0.60 | https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL05B103KB5NNNC/3886686 |
| C5, C6 | 0 | DNP | - | - | - | - | - | - | Do not buy |

All capacitors are Cut Tape, minimum order 1. Every one meets or beats the voltage and dielectric in the original spec.

---

## 5. Resistors (thick film, 1 % unless noted)

| Ref(s) | Qty | Value / size | MPN | Manufacturer | DigiKey PN | Stock | Unit price | Ext | Link |
|---|---|---|---|---|---|---|---|---|---|
| R1, R2, R3 | 6 | 0 ohm jumper, 0402 | **RMCF0402ZT0R00** (sub) | Stackpole | RMCF0402ZT0R00CT-ND | 3,464,686 | $0.11 | $0.66 | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0402ZT0R00/1756905 |
| R9 | 3 | 10 ohm, 0402 | RC0402FR-0710RL | Yageo | 311-10.0LRCT-ND | 1,397,276 | $0.10 | $0.30 | https://www.digikey.com/en/products/detail/yageo/RC0402FR-0710RL/726524 |
| R4, R7, R8, R10, R13, R14, R15, R19, R20, R21 | 15 | 10 k, 0603 | RC0603FR-0710KL | Yageo | 311-10.0KHRCT-ND | 1,437,507 | $0.028 | $0.42 | https://www.digikey.com/en/products/detail/yageo/RC0603FR-0710KL/726880 |
| R5, R6, R22 | 5 | 5.1 k, 0603 | RC0603FR-075K1L | Yageo | 311-5.10KHRCT-ND | 32,593 | $0.10 | $0.50 | https://www.digikey.com/en/products/detail/yageo/RC0603FR-075K1L/727268 |
| R11, R12 | 4 | 2.2 k, 0603 | **RMCF0603FT2K20** (sub) | Stackpole | RMCF0603FT2K20CT-ND | 137,059 | $0.10 | $0.40 | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT2K20/1760987 |
| R16, R17, R18 | 5 | 47 k, 0603 | **RMCF0603FT47K0** (sub) | Stackpole | RMCF0603FT47K0CT-ND | 403,608 | $0.10 | $0.50 | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT47K0/1761148 |
| R23 | 3 | 1.65 k, 0603 | RC0603FR-071K65L | Yageo | 311-1.65KHRCT-ND | 33,995 | $0.10 | $0.30 | https://www.digikey.com/en/products/detail/yageo/RC0603FR-071K65L/726870 |
| R24, R26, R28 | 5 | 100 k, 0603 | **RMCF0603FT100K** (sub) | Stackpole | RMCF0603FT100KCT-ND | 374,579 | $0.11 | $0.55 | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100K/1761112 |
| R25 | 3 | 1 k, 0603 | RC0603FR-071KL | Yageo | 311-1.00KHRCT-ND | 179,060 | $0.10 | $0.30 | https://www.digikey.com/en/products/detail/yageo/RC0603FR-071KL/726843 |
| R27 | 3 | 100 ohm, 0603 | RC0603FR-07100RL | Yageo | 311-100HRCT-ND | 483,063 | $0.10 | $0.30 | https://www.digikey.com/en/products/detail/yageo/RC0603FR-07100RL/726888 |

---

## 6. Off-board parts

| Item | Qty | MPN | Manufacturer | DigiKey PN | Pack | Stock | Unit price | Link | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Display | 1 | LS013B7DH03 | Sharp | 425-2903-ND | Tray | 33,724 | $12.39 | https://www.digikey.com/en/products/detail/sharp-microelectronics/LS013B7DH03/5300387 | Plugs into J3 |
| GNSS antenna | 1 | **AANI-AP-0200-1** (sub) | Abracon | 535-AANI-AP-0200-1-ND | Bulk | 741 | $6.44 | https://www.digikey.com/en/products/detail/abracon-llc/AANI-AP-0200-1/26813086 | Active, LNA + filter, U.FL/IPEX/MHF1, 100 mm cable. Datasheet: LNA input 1.8 V min, 5.0 V typ, 5 +/- 3 mA, so the 3.3 V bias works. Replaces Quectel YCGO011AA (0 stock) |
| Wi-Fi/BT antenna | 1 | ~~1461530100~~ **WRONG CONNECTOR** | Molex | WM12218-ND | Bulk | 39,215 | $2.59 | https://www.digikey.com/en/products/detail/molex/1461530100/5455886 | **Do not buy.** It has a U.FL/MHF1 plug, but ESP32-S3-MINI-1U needs **W.FL / MHF III**. Find a 2.4 GHz antenna with an MHF III / W.FL plug (see the Review section) |
| Battery | 1 | 258 | Adafruit | 1528-1838-ND | Bulk | 2,895 | $9.95 | https://www.digikey.com/en/products/detail/adafruit-industries-llc/258/5054544 | 3.7 V, 1.2 Ah Li-ion. It ends in a JST PH plug: cut the plug off and strip the wires for the J6 screw terminal (mind the polarity). The DigiKey attributes do not list a protection circuit; confirm it on Adafruit's product page |
| microSD card | 1 | Any | - | - | - | - | - | - | Not ordered from DigiKey |

---

## 7. Cost totals (USD, before shipping, tariffs and VAT)

| Group | How it was calculated | Total |
|---|---|---|
| On-board parts (sections 1-5, including U7 on backorder) | Sum of the Ext column of all 38 rows | **$80.94** |
| Off-board parts (display, GNSS antenna, Wi-Fi antenna, battery) | $12.39 + $6.44 + $2.59 + $9.95 | **$31.37** |
| Everything | $80.94 + $31.37 | **$112.31** |

---

## Results table

| Ref(s) | MPN bought | Manufacturer | DigiKey PN | Qty | Unit price | In stock? | Link | Changed from the suggestion? (why) |
|---|---|---|---|---|---|---|---|---|
| U2 | ESP32-S3-MINI-1U-N8 | Espressif Systems | 1965-ESP32-S3-MINI-1U-N8CT-ND | 1 | $5.43 | Yes (414) | https://www.digikey.com/en/products/detail/espressif-systems/ESP32-S3-MINI-1U-N8/17728863 | No |
| U7 | MAX-M10S-00B | u-blox | 672-MAX-M10S-00BCT-ND | 1 | $11.15 | **No (0), backorder** | https://www.digikey.com/en/products/detail/u-blox/MAX-M10S-00B/15712906 | No. See "U7 options" |
| U1 | TPS63001DRCR | Texas Instruments | 296-19643-1-ND | 1 | $2.90 | Yes (8,717) | https://www.digikey.com/en/products/detail/texas-instruments/TPS63001DRCR/1016476 | No |
| U5 | MMC5983MA | Memsic Inc. | 1267-MMC5983MACT-ND | 1 | $3.32 | Yes (75,809) | https://www.digikey.com/en/products/detail/memsic-inc/MMC5983MA/10452795 | No |
| U6 | BMI270 | Bosch Sensortec | 828-1091-1-ND | 1 | $4.48 | Yes (109,243) | https://www.digikey.com/en/products/detail/bosch-sensortec/BMI270/9974486 | No |
| U8 | LTC2954ITS8-1#TRMPBF | Analog Devices | 505-LTC2954ITS8-1#TRMPBFCT-ND | 1 | $7.83 | Yes (3,788) | https://www.digikey.com/en/products/detail/analog-devices-inc/LTC2954ITS8-1-TRMPBF/1232659 | No |
| U9 | LTC4054ES5-4.2#TRMPBF | Analog Devices | 505-LTC4054ES5-4.2#TRMPBFCT-ND | 1 | $5.92 | Yes (2,938) | https://www.digikey.com/en/products/detail/analog-devices-inc/LTC4054ES5-4-2-TRMPBF/962576 | No |
| U3 | TPD6E05U06RVZR | Texas Instruments | 296-39349-1-ND | 1 | $1.81 | Yes (58,426) | https://www.digikey.com/en/products/detail/texas-instruments/TPD6E05U06RVZR/4307639 | No |
| U10 | USBLC6-2SC6 | STMicroelectronics | 497-5235-1-ND | 2 | $0.54 | Yes (125,711) | https://www.digikey.com/en/products/detail/stmicroelectronics/USBLC6-2SC6/1040559 | No |
| Q1 | AO3401A | Alpha & Omega Semiconductor | 785-1001-1-ND | 2 | $0.52 | Yes (433,381) | https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3401A/1855773 | No |
| D2 | B5819W-TP | MCC | B5819W-TPMSCT-ND | 2 | $0.28 | Yes (111,105) | https://www.digikey.com/en/products/detail/mcc-micro-commercial-components/B5819W-TP/3774959 | No |
| D1 | LTST-C191KRKT | Lite-On | 160-1447-1-ND | 3 | $0.15 | Yes (1,208,391) | https://www.digikey.com/en/products/detail/liteon/LTST-C191KRKT/386837 | No |
| J1 | 12401826E412A | Amphenol ICC | 12401826E412ACT-ND | 2 | $2.26 | Yes (71,443) | https://www.digikey.com/en/products/detail/amphenol-cs-commercial-products/12401826E412A/8509551 | No |
| J3 | FH12-10S-0.5SH(55) | Hirose | HFJ110CT-ND | 1 | $1.85 | Yes (13,784) | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/FH12-10S-0-5SH-55/1110314 | No |
| J4 | DM3AT-SF-PEJM5 | Hirose | HR1964CT-ND | 1 | $3.55 | Yes (56,292) | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/DM3AT-SF-PEJM5/2533565 | No |
| J5 | U.FL-R-SMT-1(10) | Hirose | H11891CT-ND | 2 | $1.67 | Yes (439,382) | https://www.digikey.com/en/products/detail/hirose-electric-co-ltd/U-FL-R-SMT-1-10/2391570 | No |
| J6 | 1546551-2 | TE Connectivity | A112368-ND | 1 | $2.10 | Yes (1,420) | https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1546551-2/2221614 | No |
| J2 | FTS-106-01-L-S | Samtec | FTS-106-01-L-S-ND | 1 | $1.23 | Yes (1,114) | https://www.digikey.com/en/products/detail/samtec-inc/FTS-106-01-L-S/6692061 | New pick (none was chosen). The -F- finish variant has 0 stock and a 3,420 minimum |
| U4 | PEC11R-4215F-S0024 | Bourns | PEC11R-4215F-S0024-ND | 1 | $2.95 | Yes (10,670) | https://www.digikey.com/en/products/detail/bourns-inc/PEC11R-4215F-S0024/4499665 | No |
| SW1-SW5 | PTS645SM43SMTR92 LFS | Littelfuse/C&K | CKN9112CT-ND | 6 | $0.36 | Yes (119,371) | https://www.digikey.com/en/products/detail/littelfuse-c-k/PTS645SM43SMTR92-LFS/1146840 | No |
| L2 | SRN4018-2R2M | Bourns | SRN4018-2R2MCT-ND | 2 | $0.40 | Yes (58,279) | https://www.digikey.com/en/products/detail/bourns-inc/SRN4018-2R2M/3821619 | No (already a substitute for FNR4020S2R2MT) |
| L3 | LQG15HS27NJ02D | Murata | 490-2628-1-ND | 3 | $0.10 | Yes (177,666) | https://www.digikey.com/en/products/detail/murata-electronics/LQG15HS27NJ02D/662877 | No |
| C1, C9, C10 | EMK212BBJ226MG-T | Taiyo Yuden | 587-3239-1-ND | 5 | $0.53 | Yes (845) | https://www.digikey.com/en/products/detail/taiyo-yuden/EMK212BBJ226MG-T/3660080 | No |
| C7, C12, C17, C22, C24 | GRM21BR61E106KA73L | Murata | 490-5523-1-ND | 8 | $0.17 | Yes (2,257,190) | https://www.digikey.com/en/products/detail/murata-electronics/GRM21BR61E106KA73L/2334874 | No |
| C4, C11, C21, C26, C27 | CC0603KRX5R8BB105 | Yageo | 311-1445-1-ND | 8 | $0.21 | Yes (658,737) | https://www.digikey.com/en/products/detail/yageo/CC0603KRX5R8BB105/2833610 | No |
| C2, C3, C8, C13, C14, C16, C20, C25, C28 | CC0603KRX7R9BB104 | Yageo | 311-1344-1-ND | 15 | $0.08 | Yes (2,396,705) | https://www.digikey.com/en/products/detail/yageo/CC0603KRX7R9BB104/2103082 | No |
| C23 | CL10B474KA8NNNC | Samsung | 1276-2083-1-ND | 3 | $0.15 | Yes (58,378) | https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL10B474KA8NNNC/3887741 | No |
| C15, C18, C19 | CL05B103KB5NNNC | Samsung | 1276-1028-1-ND | 6 | $0.10 | Yes (3,150,517) | https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL05B103KB5NNNC/3886686 | No |
| R1, R2, R3 | RMCF0402ZT0R00 | Stackpole | RMCF0402ZT0R00CT-ND | 6 | $0.11 | Yes (3,464,686) | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0402ZT0R00/1756905 | **Yes.** Yageo RC0402JR-070RL has 0 stock |
| R9 | RC0402FR-0710RL | Yageo | 311-10.0LRCT-ND | 3 | $0.10 | Yes (1,397,276) | https://www.digikey.com/en/products/detail/yageo/RC0402FR-0710RL/726524 | No |
| R4, R7, R8, R10, R13, R14, R15, R19, R20, R21 | RC0603FR-0710KL | Yageo | 311-10.0KHRCT-ND | 15 | $0.028 | Yes (1,437,507) | https://www.digikey.com/en/products/detail/yageo/RC0603FR-0710KL/726880 | No |
| R5, R6, R22 | RC0603FR-075K1L | Yageo | 311-5.10KHRCT-ND | 5 | $0.10 | Yes (32,593) | https://www.digikey.com/en/products/detail/yageo/RC0603FR-075K1L/727268 | No |
| R11, R12 | RMCF0603FT2K20 | Stackpole | RMCF0603FT2K20CT-ND | 4 | $0.10 | Yes (137,059) | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT2K20/1760987 | **Yes.** Yageo RC0603FR-072K2L has 0 stock |
| R16, R17, R18 | RMCF0603FT47K0 | Stackpole | RMCF0603FT47K0CT-ND | 5 | $0.10 | Yes (403,608) | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT47K0/1761148 | **Yes.** Yageo RC0603FR-0747KL has 0 stock |
| R23 | RC0603FR-071K65L | Yageo | 311-1.65KHRCT-ND | 3 | $0.10 | Yes (33,995) | https://www.digikey.com/en/products/detail/yageo/RC0603FR-071K65L/726870 | No |
| R24, R26, R28 | RMCF0603FT100K | Stackpole | RMCF0603FT100KCT-ND | 5 | $0.11 | Yes (374,579) | https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT100K/1761112 | **Yes.** Yageo RC0603FR-07100KL has 0 stock |
| R25 | RC0603FR-071KL | Yageo | 311-1.00KHRCT-ND | 3 | $0.10 | Yes (179,060) | https://www.digikey.com/en/products/detail/yageo/RC0603FR-071KL/726843 | No |
| R27 | RC0603FR-07100RL | Yageo | 311-100HRCT-ND | 3 | $0.10 | Yes (483,063) | https://www.digikey.com/en/products/detail/yageo/RC0603FR-07100RL/726888 | No |
| Display | LS013B7DH03 | Sharp | 425-2903-ND | 1 | $12.39 | Yes (33,724) | https://www.digikey.com/en/products/detail/sharp-microelectronics/LS013B7DH03/5300387 | No |
| GNSS antenna | AANI-AP-0200-1 | Abracon | 535-AANI-AP-0200-1-ND | 1 | $6.44 | Yes (741) | https://www.digikey.com/en/products/detail/abracon-llc/AANI-AP-0200-1/26813086 | **Yes.** Quectel YCGO011AA has 0 stock |
| Wi-Fi/BT antenna | 1461530100 | Molex | WM12218-ND | 1 | $2.59 | Yes (39,215) | https://www.digikey.com/en/products/detail/molex/1461530100/5455886 | New pick (none was named) |
| Battery | 258 | Adafruit | 1528-1838-ND | 1 | $9.95 | Yes (2,895) | https://www.digikey.com/en/products/detail/adafruit-industries-llc/258/5054544 | New pick (none was named). Cut off the JST plug for J6 |
