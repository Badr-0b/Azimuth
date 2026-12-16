# Azimuth rev 1: PCB order guide (JLCPCB)

How to fill in the order on JLCPCB's site for the rev 1 board. The order covers **bare boards plus a solder-paste stencil, with no assembly**: the components are bought separately from DigiKey (see [docs/BOM.md](../../docs/BOM.md)) and the boards are soldered by hand.

Make each option on the order page match this guide. If the page offers something this guide doesn't cover, look into it before you change the default.

---

## 0. What to upload

**File:** `Azimuth_rev1_gerbers_2026-12-13.zip` (in this folder).

It contains 11 Gerber layers, 2 Excellon drill files (plated and non-plated) and the Gerber job file. It was exported with KiCad 10.0.0 from the board saved at 04:00 on 2026-12-12. That board is the `Azimuth.kicad_pcb` at the root of this repo (only its library references and 3D-model paths were changed for publishing; the copper is identical).

**After the upload, check that the fab's viewer shows:**

| Check | Expected |
|---|---|
| Layers detected | **4** copper layers (F.Cu, In1, In2, B.Cu) |
| Dimensions | **48.0 x 64.0 mm** (the corners have a 3 mm radius) |
| Holes | Many small vias, two large slotted holes near the USB connector, and through-holes for the encoder, header and terminal block |
| Most parts | On the **bottom** side; the top carries the display connector area, 3 buttons, the LED and the encoder |
| Silkscreen | A QR code (about 6.4 mm square) and the "Badr Obtel / Azimuth" text on **both** sides. On the top they sit left of the encoder; on the bottom, between the ESP32 module and the SW1 button |

If the size or the layer count differs, **stop**. Something was misread.

---

## 1. Board facts (measured from the files)

| Property | Value |
|---|---|
| Size | 48.0 x 64.0 mm, one board, no panel |
| Layers | 4: F.Cu signal + GND pour / In1 = 3.3 V plane / In2 = solid GND plane / B.Cu signal + GND pour |
| Thickness | 1.6 mm |
| Designed stackup | **JLC04161H-3313** (3313 prepreg 0.0994 mm, core 1.265 mm, outer copper 1 oz, inner 0.5 oz) |
| Narrowest track / gap | 0.10 mm / 0.10 mm (the fab's free limit is 0.09 / 0.09) |
| Smallest via | **0.20 mm hole, 0.45 mm pad** (93 of these); the rest are 0.30 mm holes with 0.5 or 0.6 mm pads |
| Plated slots | 0.50 mm (USB-C pins) and 1.90 mm (USB-C shell) |
| Non-plated holes | J1 (USB-C) alignment pegs: one 0.65 mm round hole and one **0.65 x 0.95 mm slot** |
| Vias in pads | **73 vias sit inside component pads**, including the IMU, the magnetometer, the GNSS module and the ESP32 (see section 3) |
| Surface finish in the design | ENIG |

---

## 2. Order options

Leave any option not listed here at its default.

| Option on the page | Choose | Why |
|---|---|---|
| Base material | **FR-4** | |
| Layers | **4** | |
| Dimensions | 48 x 64 mm (auto-detected) | Confirm it matches |
| PCB qty | **5** (the minimum) | 5 costs about the same as 2 |
| Product type | Industrial / consumer electronics | |
| Different design | **1** | |
| Delivery format | **Single PCB** | No panel |
| PCB thickness | **1.6 mm** | The impedance stackup is 1.6 mm |
| PCB color | **Green** (recommended) | Fastest build, and the easiest to inspect solder joints on. Other colors work but may add days |
| Silkscreen | White | |
| Material type | Default (FR-4 TG135-140 or TG155, whichever is the default) | |
| Surface finish | **ENIG** (1 u") | **Required.** The board has 0.5 mm-pitch LGA and USON pads. HASL leaves uneven solder bumps on pads that small, and the parts won't sit flat |
| Outer copper weight | **1 oz** | Matches the stackup |
| Inner copper weight | **0.5 oz** | Matches the 3313 stackup. 1 oz inner copper would change the stackup |
| **Impedance control** | **Yes**, stackup **JLC04161H-3313** | The GNSS antenna trace (50 ohm) and the USB pair (90 ohm) were sized for this stackup. The default 7628 stackup gives about 68 ohm and 111 ohm, both out of spec |
| **Via covering** | **Epoxy filled & capped** (also called via-in-pad, POFV) | **Important, see section 3.** If the page doesn't offer it for 4 layers, **stop and reconsider**. Don't fall back to "plugged" |
| Min via hole size / diameter | Choose the option whose **hole is 0.2 mm** | The board's smallest via is 0.20 / 0.45 mm. Don't pick 0.15 mm (costs more and isn't needed). Don't leave it at 0.3 mm (wrong for this board) |
| Board outline tolerance | Regular (+/-0.2 mm) | |
| Confirm production file | **Yes** | The fab sends back its processed images for approval before production. Check them against the renders in `reports/` before approving |
| Mark on PCB / remove order number | **Your choice** | The board has no placeholder for the fab's order number, so the fab picks a spot itself, and it could land on a QR code (making it unscannable) or the name text. "Remove mark" avoids that for a small fee; the default is otherwise harmless |
| Electrical test | Flying probe, full test (the 4-layer default) | |
| Gold fingers / castellated holes / edge plating / press-fit / half-hole | **No** | |
| 4-wire Kelvin test, UL marking, special stackup requests | No / default | |
| **PCB assembly** | **OFF** | The boards are hand-soldered |

### Stencil (SMT-Stencil section, add it to the same order)

| Option | Choose | Why |
|---|---|---|
| Stencil | **Yes** | Five parts have pads underneath the body and need paste with hot air or a hotplate: U5 LGA-16, U6 LGA-14, U7 LCC-18, U1 VSON-10 with a thermal pad, U3 USON-14 |
| Stencil type | **Non-framework (frameless)** | Cheaper and smaller to ship; fine for hand use |
| Stencil side | **Top & Bottom (on a single stencil)** | Most paste is on the bottom; the top only has the buttons and the LED, but it costs nothing extra on one stencil. "Bottom only" is also acceptable |
| Thickness | **0.12 mm** (default) | Good for the 0.5 mm-pitch LGAs and the ESP32 module pads |
| Size | The smallest offered size that fits a 48 x 64 mm board | |
| Electropolishing | Optional | Paste releases a bit cleaner from fine apertures; small extra cost |
| Fiducials | None / default | Not needed for hand use |

### Order remark (paste into the remarks/notes field)

> J1 (USB-C) has two non-plated alignment-peg holes: one 0.65 mm round and one 0.65 x 0.95 mm slot. If the 0.65 mm non-plated slot is below your minimum, a plated slot of the same size is acceptable (the pegs carry no signal). Via-in-pad is intentional: please epoxy fill and cap all vias.

---

## 3. Why "epoxy filled & capped" matters

The router placed **73 vias inside component pads**. Many sit on the GND and 3.3 V pins of:
- the BMI270 IMU (pads 0.25 mm wide, narrower than the 0.30 mm via hole)
- the MMC5983MA magnetometer
- the MAX-M10S GNSS module
- the ESP32-S3 module

With ordinary tented vias, the hole stays open wherever it sits inside a pad. When solder melts it drains down the hole, and on the tiny LGA pads that can leave the pin unsoldered. Epoxy filling and capping plates over the hole so the pad is flat and solid.

- **This is the one option that most affects whether the board works first try**, so don't skip it to save money.
- If it isn't available or is very expensive, weigh the price against the risk above before you decide.

---

## 4. One part to buy from the fab's parts store, not DigiKey

**U7, u-blox MAX-M10S-00B** (GNSS module) is a 20-week backorder at DigiKey.
- The fab's parts store (LCSC) has it in stock: part number **C4153167**, about 212 pieces and about $10.78 each (checked 2026-12-04).
- Buy **1** (or 2 as a spare) and ship it together with the PCB order if the site allows combining shipments.
- Make sure it is exactly **MAX-M10S-00B**, not "-00B-01".

---

## 5. Don't

- Don't enable PCB assembly, and don't upload a BOM or a position file.
- Don't change the thickness, the copper weights or the stackup from the values above.
- Don't accept a suggestion from the site to panelize the board or to change the design.
- Review the cart summary against this guide before you pay.

---

## 6. Keep a record

After ordering, keep:
- the order number, and the final option summary as shown in the cart
- the price of each line (PCB, stencil, the via option, the U7 part, shipping)
- any question or warning the site showed, and how it was answered
- later: the "confirm production file" images, when the fab sends them
