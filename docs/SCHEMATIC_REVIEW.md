# Schematic Connection Review — COMPASS ESP32-S3

**Project:** `Azimuth.kicad_sch` (rev A, KiCad 10)
**Scope:** Connectivity + supporting topology of the six datasheet ICs (U1, U2, U3, U5, U6, U7)
verified against the datasheets listed in [datasheets.md](datasheets.md), plus (Rev 4) the **µSD card slot (J4)** and
**USB-C programming path (J1)**. This report is the analysis tool's output; no schematic edits were
made by the tool.

> **Rev 4 (latest).** Tracks an iteratively-fixed schematic. Resolved across revisions: the critical
> I²C short (Rev 2), the GNSS active-antenna bias network (Rev 3, Quectel YCGO011AA + u-blox
> reference), and the µSD card slot review (Rev 4). See the **Resolved** Critical banner, the
> updated U5/U6/U7 entries, and the new **SD card & USB-C** section below. One small open item
> remains (a DAT0 pull-up) — flagged in that section.

---

## How this was checked

KiCad stores connectivity geometrically (pins at coordinates, joined by wires/labels/power-ports),
not as net attributes, and `kicad-cli` was not available when this review was done. So the netlist was reconstructed with a
geometry-aware parser (not included in this repo) that:

- reads each `lib_symbol` pin offset and transforms it through every instance's placement
  (position / rotation / mirror), auto-calibrating the transform (85% of pins land exactly on a
  wire/label/junction; the 4 transform sign-conventions were scored and the best chosen);
- builds nets by union-find over wire endpoints + pins + labels + power ports, with a tight
  0.01 mm node-on-segment tolerance, **plus KiCad's same-name label/power merging** (so a stray
  label that names the wrong wire shows up as the real short it will become in KiCad);
- was validated: all six ICs are at rotation 0 (immune to the only ambiguous transform parameter),
  U1's mirror resolved correctly, and the rotation ambiguity was proven to change nothing but the
  pin1/pin2 numbering of non-polarized 2-terminal passives.

Each symbol's pin **names/numbers were also confirmed against the datasheet pinout** — so these
findings catch both wiring mistakes and any symbol-pinout mistakes (there were none; all six symbols
match their datasheets).

---

## Summary

| Severity | Count | Items |
|---|---|---|
| 🔴 Critical | ~~1 cluster~~ → **0 (RESOLVED in Rev 2)** | I²C bus short + magnetometer not on bus — **fixed & verified** |
| 🟠 Warning | **0** | C5/C6 confirmed DNP; R9/R10 warning cleared (parts removed) |
| 🔵 Info / minor | 3 | IO0 strap, V_BCKP, EN double-RC · **RF bias network: DONE (L2=27 nH LQG15HS27NJ02D, R9=10 Ω, C15=10 nF)** |
| 🟡 Open (small) | 1 | **µSD DAT0 (FSPIQ) pull-up missing** — add 10 kΩ to 3.3 V for complete 4-bit pull-up set |

**IC verdicts:** U1 buck ✅ · U2 ESP32-S3 ✅ · U3 ESD array ✅ · **U5 magnetometer ✅ (fixed)** ·
U6 IMU ✅ · U7 GNSS ✅ (active-antenna config verified)
**Peripherals (Rev 4):** µSD card (J4) ✅ 4-bit SDIO wired + ESD + detect (1 pull-up open) ·
USB-C (J1) ✅ direct ESP32-S3 USB programming, no UART needed

**Bottom line:** **All six ICs verify clean; no Critical or Warning items remain.** The original fatal
I²C defect (SCL/SDA shorted to 3.3 V + magnetometer not on the bus) is corrected and re-checked: the
bus is now `ESP32 ⇄ MMC5983MA ⇄ BMI270` with a single 2k2 pull-up pair (R11/R12) and no rail short.
The Quectel YCGO011AA active antenna is correctly supported by the VCC_RF feed (LNA_EN NC, J5 U.FL
mates IPEX MHF I). The RF antenna-bias network has been **brought to the u-blox reference and verified**
(L2 = 27 nH `LQG15HS27NJ02D`, R9 = 10 Ω series limiter, C15 = 10 nF). **No open electrical issues
remain** — only housekeeping (set C5/C6 DNP attribute).

---

## ✅ RESOLVED (was 🔴 CRITICAL) — I²C bus shorted to VDD33, and magnetometer not on the bus

> **Rev 2 — FIXED & VERIFIED.** R9 and R10 were deleted and the magnetometer's bus pins rewired.
> Re-extraction of the updated schematic confirms the short is gone and both sensors are on the bus:
>
> - **SCL net** = `R11.1` (pull-up) + `U2.13 (IO9)` + `U5.1 (SCL)` + `U6.13 (SCX)` — **no VDD33** ✅
> - **SDA net** = `R12.1` (pull-up) + `U2.12 (IO8)` + `U5.16 (SDA)` + `U6.14 (SDX)` — **no VDD33** ✅
> - `VDD33` no longer contains any SCL/SDA/IO8/IO9/SCX/SDX pins; net-name conflict list shows only
>   the expected GPIO aliases (IO9=SCL, IO8=SDA, JTAG names) — no rail short.
>
> Single 2k2 pull-up pair (R11/R12), magnetometer powered from VDD33, CAP pin → C12 (10 µF) → GND.
> **Nothing further to do here.** The original defect detail is kept below for the record.

<details><summary>Original Rev 1 defect (now fixed) — click for detail</summary>

This was one tangled defect in the U5 area, made of four linked mistakes. Net evidence at Rev 1
(post name-merge, i.e. what KiCad would have built):

> `VDD33` net wrongly contained: `U2.13 (IO9/SCL)`, `U2.12 (IO8/SDA)`, `U6.13 (SCX)`,
> `U6.14 (SDX)`, plus the `SCL` and `SDA` labels — i.e. **SCL = SDA = VDD33 = 3.3 V.**

| # | Defect | Where (coords, mm) | Datasheet says | Consequence |
|---|---|---|---|---|
| C1 | `SCL` label is stamped on the **VDD33 rail wire**, not on the bus | label at (438.15, 133.35), sitting on wire (438.15, 129.54)→(438.15, 134.62) which ties to the VDD33 power port | SCL is the open-drain I²C clock; must be its own net pulled to VDD33 only via R11 | KiCad merges all `SCL` labels → **SCL shorted to 3V3.** Clock stuck high. |
| C2 | `SDA` label is stamped on the **VDD33 rail wire**, not on the bus | label at (514.35, 133.35) on wire (514.35, 129.54)→(514.35, 134.62) → VDD33 | SDA is open-drain I²C data | **SDA shorted to 3V3.** Data stuck high. |
| C3 | U5 pin 1 (SCL/SPI_SCK) does **not** reach the SCL bus | U5.1 → R9 (2k2) → VDD33 only; net `{U5.1, R9.2}` is otherwise isolated | Pin 1 = "Serial Clock Line for I²C/SPI bus" (p.9) | Magnetometer clock never connects to the bus. |
| C4 | U5 pin 16 (SDA/SPI_SDI) does **not** reach the SDA bus | U5.16 → R10 (2k2) → VDD33 only; net `{U5.16, R10.2}` isolated | Pin 16 = "Serial Data Line for I²C/SPI bus" (p.9) | Magnetometer data never connects to the bus. |

**Why it matters:** C1+C2 alone tie the shared I²C SCL and SDA to 3.3 V. That disables the bus for
**every** device on it — not just the magnetometer (U5) but also the **BMI270 IMU (U6)**, which is
otherwise wired perfectly. The ESP32's IO8/IO9 would also be driving into a hard 3.3 V short.

**The real I²C bus is otherwise correct** and is a separate net today:
SCL = `U6.13 (SCX)` + `R11` pull-up (2k2→VDD33) + ESP32 `IO9`; SDA = `U6.14 (SDX)` + `R12` pull-up
(2k2→VDD33) + ESP32 `IO8`. The pull-ups R11/R12 are right.

**Suggested fix (in KiCad):**
1. **Move the `SCL` label** off the VDD33 rail wire and onto U5 pin 1's wire stub; **move the `SDA`
   label** onto U5 pin 16's stub. This makes U5.1 join the SCL net and U5.16 join the SDA net, and
   removes the labels from the VDD33 rail (clearing the short).
2. **Re-evaluate R9 and R10 (2k2).** As drawn they run from U5.1/U5.16 to VDD33 — i.e. a second,
   wrong pair of "pull-ups" that is the mechanism of defects C3/C4. The bus already has pull-ups
   (R11/R12), so **R9/R10 are most likely erroneous and should be deleted**, with U5.1→SCL and
   U5.16→SDA wired directly. (If R9/R10 were intended as series resistors, their far ends must go to
   the SCL/SDA *bus*, not to VDD33 — but series R on I²C is unusual; deletion is cleaner.)
3. After the change, confirm `VDD33` no longer lists any SCL/SDA/IO8/IO9/SCX/SDX pins, and that
   `SCL`/`SDA` each contain exactly: the ESP32 pin, U6's SCX/SDX, U5's pin 1/16, and one pull-up.

> Note: U5's power side was already **correct** — VDD(2), VDDIO(13) and CS(4) all sit on VDD33
> (datasheet p.9: "Tie [CS] to VDDIO for I²C"), and CAP(10)→C12(10µF)→GND matches the datasheet's
> "Connect a 10 µF capacitor for SET/RESET." Only the two bus pins and the two mis-placed labels were
> wrong.

</details>

---

## 🟠 WARNING

**W1 — ~~USB data caps C5 / C6 have no value~~ → RESOLVED (Rev 2): C5/C6 are DNP by design.**
Confirmed by the designer: C5 (USB_D+→GND) and C6 (USB_D-→GND) are intentionally **Do-Not-Place**
(footprint placeholders for optional USB filtering, left unpopulated). This is fine for the ESP32-S3
full-speed USB. **Only housekeeping:** set the **DNP attribute** on C5/C6 in KiCad (and exclude from
BOM/position files) so assembly doesn't fit a part. Series R2/R3 = 0 Ω are fine.

**W2 — ~~R9 / R10 redundant/mis-wired~~ → CLEARED (Rev 2).** R9 and R10 were deleted; the
magnetometer bus pins now go directly to SCL/SDA with R11/R12 as the sole pull-ups. No longer an
issue.

---

## 🔵 INFO / minor (no action strictly required)

- **IO0 boot strap (U2.4):** only the boot button SW2 (→GND); no external pull-up/cap. Works via the
  chip's internal weak pull-up (datasheet Table 4-1: GPIO0 default weak pull-up = SPI boot). Optional
  to add 10 kΩ→3V3 + 0.1 µF for noise margin.
- **V_BCKP (U7.6) → VDD33:** GNSS backup supply tied to the main rail; no coin cell/super-cap. Valid,
  but no hot-start / RTC retention across a full power loss. By design — confirm that's intended.
- **LNA_EN (U7.13) left NC — verified CORRECT for the chosen antenna (Rev 2).** Antenna =
  **Quectel YCGO011AA** active GNSS-L1: LNA bias **2.7–3.6 V, ≤ 8 mA** (datasheet §4), connector
  **IPEX MHF I**. It is fed from **VCC_RF** = VCC−0.1 ≈ **3.2 V @ up to 50 mA** (MAX-M10S Table 13) via
  L2 → RF_IN/J5. 3.2 V is inside 2.7–3.6 V and 8 mA ≪ 50 mA → **powered directly, no LNA_EN switch
  needed**; VCC_RF auto-gates in backup. Leave LNA_EN unconnected. 17 dB LNA gain is fine for the
  MAX-M10S default internal-LNA mode (no attenuator needed).
- **J5 connector — verified COMPATIBLE (Rev 2).** Footprint =
  `Connector_Coaxial:U.FL_Hirose_U.FL-R-SMT-1_Vertical`. Hirose **U.FL ↔ IPEX MHF I are
  intermateable** (same 2 mm micro-coax standard), so it mates the YCGO011AA plug directly. ✅
- **RF antenna-bias network — align with u-blox reference (only open RF item).** Source: u-blox
  *MAX-M10S Integration Manual* UBX-20053088 R05, §4.3.4 + Fig 28 + Tables 53/54. The bias choke must
  **resonate at GNSS L1** to present **> 500 Ω** there; a part whose SRF is *below* L1 goes capacitive
  and fails this (e.g. Murata LQG15HS68NJ02 has SRF = 800 MHz → **wrong**). u-blox reference network is
  `VCC_RF → R8 → node → [C14 to GND] → L3 → RF_IN`:
  **Rev 3 status — IMPLEMENTED & VERIFIED.** The board now reads
  `VCC_RF → R9 (10 Ω) → [C15 10 nF to GND] → L2 (27 nH) → RF_IN/J5` — matches the u-blox reference.
  - **L2 = 27 nH ✅** — exact part **Murata `LQG15HS27NJ02D`** (0402): 27 nH ±5%, **SRF 1.7 GHz**
    (above L1 → high |Z| at 1.575 GHz, meets > 500 Ω), 350 mA rating (> 300 mA). Verified on Murata's
    datasheet. (The 68 nH LQG15HS68NJ02D is **wrong** — SRF 800 MHz, below L1.)
  - **Series current-limiter = 10 Ω ✅** — implemented as **R9** (u-blox calls it "R8"; on this board
    R8 is already the SD DAT1 pull-up, so R9 is the correct free designator). In the VCC_RF feed, not
    the RF path. Power is trivial (≤ 25 mW at the 50 mA fault limit); any 0402+ is fine.
  - **C15 = 10 nF (= u-blox C14) ✅**, on the post-resistor node.
  - No external DC block needed (RF_IN has an internal one; u-blox's 47 pF C18 appears only in the
    antenna-supervisor designs, which this board does not use).
  > History: Rev 1/2 of this report guessed ~68 nH — that was wrong (higher nH lowers SRF). The
  > authoritative value is **27 nH** (u-blox Table 54), confirmed by the LQG15HS27NJ02D SRF of 1.7 GHz.
- **EN reset (U2.45):** R4(10 k pull-up) + C4(1 µF) + R1(0 Ω) + SW1, with C3(0.1 µF) also on the
  button node — two RC elements where one suffices. Harmless; the chip's "do not leave EN floating"
  requirement is satisfied.
- **BMI270 decoupling:** C13/C14 (100 nF) are on VDD33; ensure one sits right at U6 VDD (pin 8) and
  ideally a second at VDDIO (pin 5) in layout.

---

## Corrected "should-connect-to" checklist (per IC)

Use this while fixing in KiCad. ✅ = matches datasheet & correctly wired. ❌ = wrong, fix needed.
Datasheet pin names are from each part's pinout table (MMC5983MA p.9; AP63203 p.2; TPD6E05U06
Table 4-3; BMI270 Table 22; MAX-M10S Table 10; ESP32-S3-MINI-1 Table 3-1).

### U1 — AP63203WU-7 (buck, fixed 3.3 V) — all ✅
| Pin | Name | Should connect to | Status |
|---|---|---|---|
| 1 | FB | VOUT (= VDD33) directly — **fixed-3.3 V part, no divider** | ✅ VDD33 |
| 2 | EN | VIN or always-on | ✅ VBUS |
| 3 | VIN | 5 V input | ✅ VBUS (+ C7 10 µF) |
| 4 | GND | GND | ✅ |
| 5 | SW | inductor + BST cap | ✅ L1(4.7 µH)→VDD33, C8(100 nF) |
| 6 | BST | 100 nF to SW | ✅ C8 |

### U2 — ESP32-S3-MINI-1U — all ✅ (pinout exact)
| Pin | Name | Should connect to | Status |
|---|---|---|---|
| 3 | 3V3 | VDD33 + decoupling | ✅ (22µF×3 + 0.1µF) |
| 1,2,42,43,46–65 | GND | GND | ✅ |
| 4 | IO0 | boot strap (button/pull-up) | ✅ SW2 (internal PU) |
| 12 | IO8 | SDA | ✅ on SDA bus (Rev 2 verified) |
| 13 | IO9 | SCL | ✅ on SCL bus (Rev 2 verified) |
| 14/15 | IO10/IO11 | FSPICS0 / FSPID (SD) | ✅ |
| 23/24 | IO19/IO20 | USB_D- / USB_D+ via R2/R3 | ✅ |
| 29 | IO34 | GNSS TIMEPULSE | ✅ |
| 35/36/37/38 | IO39/40/41/42 | TCK/TDO/TDI/TMS (J2) | ✅ |
| 39/40 | TXD0/RXD0 | UART header J3 + GNSS | ✅ |
| 45 | EN | pull-up + cap + reset btn | ✅ R4/C4/SW1 |

### U3 — TPD6E05U06RVZR (ESD array) — all ✅
| Pin | Name | Should connect to | Status |
|---|---|---|---|
| 5, 10 | GND | GND | ✅ |
| 8 / 9 | D3- / D3+ | two SD lines | ✅ DAT2 / DAT1 |
| 11 / 12 | D2- / D2+ | two SD lines | ✅ FSPICS0 / FSPIQ |
| 13 / 14 | D1- / D1+ | two SD lines | ✅ FSPID / FSPICLK |
| 1,2,3,4,6,7 | NC | float or GND | ✅ NC |

### U5 — MMC5983MA (magnetometer) — ✅ all (Rev 2: bus pins/labels fixed)
| Pin | Name | Should connect to | Currently | Status |
|---|---|---|---|---|
| 1 | SCL/SPI_SCK | **SCL bus** | IO9 (SCL net) | ✅ fixed |
| 2 | VDD | VDD33 (2.8–3.6 V) | VDD33 | ✅ |
| 4 | SPI_CS | VDDIO (=VDD33) for I²C | VDD33 | ✅ |
| 9, 11 | GND | GND | GND | ✅ |
| 10 | CAP | 10 µF to GND | C12(10 µF)→GND | ✅ |
| 13 | VDDIO | VDD33 | VDD33 | ✅ |
| 16 | SDA/SPI_SDI | **SDA bus** | IO8 (SDA net) | ✅ fixed |
| 3,5,6,7,8,12,14,15 | NC / SPI-only / INT | NC for I²C | NC | ✅ |
| — | (labels) | SCL/SDA now on pins 1/16, off the VDD33 rail | corrected | ✅ fixed |

### U6 — BMI270 (IMU) — ✅ all (Rev 2: bus short cleared)
| Pin | Name | Should connect to (I²C mode, Table 22) | Status |
|---|---|---|---|
| 1 | SDO | GND (→ addr 0x68) | ✅ GND |
| 2 / 3 | ASDx / ASCx | VDDIO **or DNC** (never GND) | ✅ VDD33 |
| 5 / 8 | VDDIO / VDD | VDD33 | ✅ |
| 6 / 7 | GNDIO / GND | GND | ✅ |
| 12 | CSB | VDDIO (selects I²C) | ✅ VDD33 |
| 13 / 14 | SCx / SDx | SCL / SDA | ✅ on SCL/SDA bus (Rev 2 verified) |
| 4,9,10,11 | INT1/INT2/OCSB/OSDO | DNC if unused | ✅ NC |

### U7 — MAX-M10S (GNSS) — all ✅ (active-antenna config verified, Rev 2)
| Pin | Name | Should connect to (Table 10) | Status |
|---|---|---|---|
| 1,10,12 | GND | GND | ✅ |
| 2 / 3 | TXD / RXD | host RX / host TX (crossover) | ✅ RXD0 / TXD0 |
| 4 | TIMEPULSE | PPS to MCU | ✅ IO34 |
| 6,7,8 | V_BCKP/V_IO/VCC | supply (1.76–3.6 V) | ✅ VDD33 |
| 11 | RF_IN | antenna (internal DC block) | ✅ J5 (U.FL) + L2 bias |
| 14 | VCC_RF | RF supply out → bias tee → YCGO011AA (3.2 V, ≤8 mA OK) | ✅ R9(10 Ω)+C15(10 nF)+L2(27 nH) |
| 15 | VIO_SEL | **open for 3.3 V I/O** | ✅ NC |
| 13 | LNA_EN | NC (antenna fed from VCC_RF; auto-gated) | ✅ NC verified |
| 5,9,16,17,18 | EXTINT/RESET/SDA/SCL/SAFEBOOT | leave open if unused | ✅ NC |

---

## µSD card slot (J4) & USB-C programming (J1) — Rev 4

### µSD card (J4, Hirose DM3AT) — 4-bit SDIO, ✅ with one pull-up open

Wired as a **4-bit SD/SDIO** interface on ESP32-S3 GPIOs, all signal lines ESD-protected via U3.

| SD pin | Signal | → ESP32 | Pull-up | ESD (U3) | Status |
|---|---|---|---|---|---|
| 5 | CLK | IO12 (FSPICLK) | host-driven | D1+ | ✅ |
| 3 | CMD | IO11 (FSPID) | **R14 10k → 3V3** | D1- | ✅ |
| 7 | DAT0 | IO13 (FSPIQ) | **MISSING** | D2+ | ❌ add 10k |
| 8 | DAT1 | IO5 | R8 10k → 3V3 | D3+ | ✅ |
| 1 | DAT2 | IO6 | R7 10k → 3V3 | D3- | ✅ |
| 2 | DAT3/CS | IO10 (FSPICS0) | **R10 10k → 3V3** | D2- | ✅ |
| 4 | VDD | VDD33 | — local decouple C16(100nF)+C17(10µF) | — | ✅ |
| 6 / SH | VSS / shield | GND | — | — | ✅ |
| 10 | DET_A (card detect) | IO4 | **R13 10k → 3V3** | — | ✅ |
| 9 | DET_B | GND | — | — | ✅ |

- **Mode:** DAT1/DAT2 now routed to IO5/IO6 (Rev 4) → full **4-bit SDIO** capable (use the
  `SD_MMC` / SDMMC 4-bit driver). SPI mode also remains usable on the same pins.
- **🟡 OPEN — add a 10 kΩ pull-up from DAT0 (FSPIQ) to 3.3 V** (e.g. R15, branch off the wire, not in
  series). This completes the SD-spec pull-up set on CMD + DAT0–3; currently 4 of 5 are present.
- Card-detect (R13) reads HIGH = no card, LOW = card inserted ✅. Local SD-VDD decoupling present ✅
  (place C16/C17 physically at J4 pin 4 in layout). All six data/clock lines ESD-protected by U3 ✅.
- History (Rev 4 fixes): R10 CS pull-up was first wired **in series** (broke the CS line) — corrected
  to a proper branch-to-3V3; C16/C17 decouplers and R13/R14 pull-ups added; DAT1/DAT2 wired to IO5/IO6.

### USB-C (J1) — direct ESP32-S3 programming, ✅ no UART needed

The ESP32-S3's **built-in USB-Serial-JTAG** (IO19/IO20) is wired straight to the connector, so code
uploads and the serial console work over USB-C directly — **no external USB-UART chip or UART header
required** (the J3 TXD0/RXD0 header is an optional fallback).

| Net | Connection | Status |
|---|---|---|
| USB_D- | IO19 (U2.23) → R2(0Ω) → J1 D- (A7/B7) | ✅ native USB |
| USB_D+ | IO20 (U2.24) → R3(0Ω) → J1 D+ (A6/B6) | ✅ native USB |
| CC1/CC2 | R5/R6 = 5.1 kΩ → GND (device/UFP Rd) | ✅ presents as sink, pulls 5 V VBUS |
| VBUS | → U1 buck → 3V3 (powers board) | ✅ powered + programmed over one cable |
| Boot/Reset | SW2→IO0 (boot), SW1→EN (reset) | ✅ manual download mode available |

- esptool/Arduino/PlatformIO auto-reset into download mode over USB-Serial-JTAG (no buttons needed in
  the normal case). Caveat: don't repurpose IO19/IO20 in firmware or USB console is lost.

---

## Power tree (verified)
`USB-C VBUS (5 V)` → `U1 AP63203 buck` → `VDD33 (3.3 V)` → all ICs. Input cap C7(10 µF), output
C1/C9/C10(22 µF)+C2(0.1 µF). Alt 5 V input on screw terminal **J7.2 = VBUS** is paralleled with USB
VBUS with no OR-ing diode — **do not power USB and J7 simultaneously** (minor note).

*Generated by static analysis of `Azimuth.kicad_sch` against the six datasheets. Every Critical/Warning
item cites the datasheet pin/figure and the exact net so you can confirm independently in KiCad.*
