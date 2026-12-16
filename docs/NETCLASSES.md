# COMPASS ESP32-S3: net classes and routing requirements

Rev 1, 2026-11-27. Applies to `Azimuth.kicad_pcb` (48 x 64 mm, 4 layers, unrouted).

Files this document describes:

| File | What it holds |
|---|---|
| `Azimuth.kicad_pro` | The 8 net classes, the name patterns that assign every net to a class, and the predefined track/via/diff-pair size lists |
| `Azimuth.kicad_dru` | Custom DRC rules that enforce what a net class cannot express (no vias on RF and switch nodes, width windows, length, skew, magnetometer keep-off) |

Tag legend used below: **[DS]** read from a datasheet listed in [datasheets.md](datasheets.md) (or the TI TPS63001 datasheet), **[FAB]** JLCPCB published capability, **[CALC]** calculated here (method in section 2.5), **[STD]** industry standard, **[ASSUMED]** an assumption, stated so you can check it.

---


> **Revision 2026-12-04 (routed board).** The board was autorouted at 0.10 mm track and space. Clearance of the
> Default, SD_BUS, USB_D, POWER, PWR_3V3 and GND classes is now 0.10 mm (fab minimum 0.09). Section 3.1's table
> gives 39 mV of crosstalk for 10 mm at 0.10 mm, about 20x under the ESP32 input margin, and 0.10 mm is still
> above IPC-2221 spacing for 0-15 V. SW_NODE (0.20) and GNSS_RF (0.30) are unchanged. USB pair DRC floor is
> 0.10 / 0.10 mm (about 98 ohm, inside 90 ohm +-15 %). U3's NC pins 1-4, 6 and 7 are tied to the IO pin facing
> them (14, 13, 12, 11, 9, 8) so the SD lines can run straight through U3, as TI's pin table allows.
> POWER tracks inside J1's courtyard may neck to 0.20 mm (USB-C VBUS pads are 0.30 mm at 0.50 mm pitch).

## 0. How to use it while routing

1. In the PCB editor top toolbar set **Track: use netclass width** and **Via: use netclass sizes**. Then pressing `X` on any pad routes with that net's class width, clearance and via automatically. Nothing has to be assigned by hand: every net is matched by name pattern (section 1.2).
2. USB: click a `/USB_D+` or `/USB_D-` pad and press `6` (Route Differential Pair). The router uses 0.15 mm width and 0.18 mm gap from the `USB_D` class.
3. Where a class width is wider than the pad you are entering (fine-pitch parts: U1, J1, J3, U5, U6), press `W` / `Shift+W` to step to a narrower predefined width (list: 0.15, 0.16, 0.2, 0.25, 0.3, 0.4, 0.6, 0.8, 1.0) for the last 1 mm or less into the pad. DRC enforces a floor per class so a neck-down cannot be too thin (section 6).
4. Run DRC. The custom rules report by rule name, for example `Items not allowed (rule 'GNSS_RF no vias')`.

---

## 1. Net classes

### 1.1 Values

| Class | Track (mm) | Clearance (mm) | Via pad / drill (mm) | Diff pair w / gap (mm) | Basis in one line |
|---|---|---|---|---|---|
| Default | 0.15 | 0.15 | 0.45 / 0.20 | (0.15 / 0.18) | 51 ohm microstrip on this stackup, all these nets carry under 50 mA, 1.7x JLC min width |
| GND | 0.40 | 0.15 | 0.45 / 0.20 | | Pad-to-via stubs: 0.18 nH/mm at 0.40 vs 0.31 nH/mm at 0.15 |
| POWER | 0.60 | 0.20 | 0.60 / 0.30 | | 1.5 A at 10 C rise (IPC-2152); worst real load 1.1 A |
| PWR_3V3 | 0.40 | 0.15 | 0.45 / 0.20 | | 1.2 A (TPS63001 max output) at 10 C rise |
| SW_NODE | 0.60 | 0.20 | vias forbidden | | Inductor current: 1.2 A average, 2.0 A peak limit |
| USB_D | 0.15 | 0.20 | 0.45 / 0.20 | 0.15 / 0.18 | 90.7 ohm differential (masked), USB 2.0 needs 90 ohm +-15 % |
| GNSS_RF | 0.16 | 0.30 | vias forbidden | | 49.1 ohm grounded coplanar line, 0.30 mm gap to GND pour |
| SD_BUS | 0.15 | 0.20 | 0.45 / 0.20 | | 51 ohm lines; 0.20 spacing cuts crosstalk 30 % vs 0.15 |

The diff-pair values on non-USB classes are placeholders KiCad requires; only `USB_D` uses them.

### 1.2 Net assignment (patterns in the project file)

| Class | Nets |
|---|---|
| GNSS_RF | `Net-(J5-In)` (U7 RF_IN, J5 U.FL centre, L3 bias inductor) |
| USB_D | `/USB_D+`, `/USB_D-` (J1, U10, R2/R3), `Net-(U2-USB_D+)`, `Net-(U2-USB_D-)` (R2/R3 to U2) |
| SW_NODE | `Net-(U1-L1)`, `Net-(U1-L2)` (TPS63001 to L2) |
| POWER | `VBUS`, `VSYS`, `/LiPO_positive` |
| PWR_3V3 | `VDD33` |
| SD_BUS | `/FSPICLK`, `/FSPID`, `/FSPIQ`, `/FSPICS0`, `/DAT1`, `/DAT2` |
| GND | `GND` |
| Default (38 nets) | `/EN`, `/IO0`, `/IO1`, `/IO2`, `/IO4`, `/IO7`, `/IO14`, `/IO15`, `/IO16`, `/IO17`, `/IO18`, `/IO21`, `/IO34`, `/IO38`, `/IO47`, `/IO48`, `/PDT`, `/RXD0`, `/TXD0`, `/SCL`, `/SDA`, `/TCK`, `/TDI`, `/TDO`, `/TMS`, `/V-REG_EN`, `/VINA`, `Net-(C15-Pad2)`, `Net-(C3-Pad2)`, `Net-(D1-K)`, `Net-(J1A-CC1)`, `Net-(J1A-CC2)`, `Net-(R22-Pad1)`, `Net-(U5-CAP)`, `Net-(U7-VCC_RF)`, `Net-(U8-*PB)`, `Net-(U9-CHRG)`, `Net-(U9-PROG)` |

Verified by loading the board with KiCad's Python API: all 56 connected nets resolve to the class above.

### 1.3 What changed from the previous classes

| Class | Before | Now | Reason |
|---|---|---|---|
| Default | 0.20 / 0.15 | 0.15 / 0.15 | 0.20 is 44 ohm here; 0.15 is 51 ohm and frees routing space around 0.5 mm pitch parts |
| POWER | 0.50 / 0.15, via 0.6/0.3 | 0.60 / 0.20 | 0.50 carries 1.36 A at 10 C; design point is 1.5 A |
| PWR_3V3 | 0.30 / 0.15, via 0.6/0.3 | 0.40 / 0.15, via 0.45/0.2 | 0.30 carries 1.02 A at 10 C, regulator can deliver 1.2 A; small vias suit the 48-pad net |
| SW_NODE | 0.60 / 0.15 | 0.60 / 0.20, no vias | Clearance raised for the dV/dt node; vias forbidden |
| USB_D | 0.15 / 0.13 clr, gap 0.13 | 0.15 / 0.20 clr, gap 0.18 | Gap 0.13 gives about 85 ohm masked; 0.18 gives 90.7 |
| GNSS_RF | 0.16 / 0.30 | 0.16 / 0.30 (re-derived) | Old number used Er 4.5, h 0.10; with the real 3313 prepreg (Er 4.1) 0.16 still lands at 49-52 ohm |
| SD_BUS, GND | (none) | new | See 3.2 and 3.8 |

---

## 2. Inputs the numbers are built on

### 2.1 Stackup (from the board file; it is JLCPCB JLC04161H-3313)

| Layer | Material | Thickness (mm) | Er |
|---|---|---|---|
| F.Cu | copper, 1 oz | 0.035 | |
| prepreg | 3313 | 0.0994 | 4.1 |
| In1.Cu | copper, 0.5 oz | 0.0152 | |
| core | FR4 | 1.265 | 4.6 |
| In2.Cu | copper, 0.5 oz | 0.0152 | |
| prepreg | 3313 | 0.0994 | 4.1 |
| B.Cu | copper, 1 oz | 0.035 | |

**Ordering requirement:** order the board with impedance control on **JLC04161H-3313**. JLCPCB's default 4-layer stack is JLC04161H-7628 (0.2104 mm prepreg, Er 4.4) [FAB]. On 7628 the same copper becomes [CALC]: GNSS_RF 67.8 ohm, USB pair 111.5 ohm (outside USB's 103.5 ohm limit), Default 72 ohm. A 50 ohm line on 7628 would need 0.36 mm.

The stackup is symmetric: F.Cu over In1 is the same geometry as B.Cu over In2, so every impedance number here is valid on both outer layers **as long as the inner layer next to it is solid GND**.

### 2.2 Fabrication limits (JLCPCB rigid FR-4, 4 layers) [FAB]

| Item | JLC limit | Used here |
|---|---|---|
| Trace / space, 1 oz outer and 0.5 oz inner | 0.09 / 0.09 mm | 0.15 / 0.15 minimum in classes; board floor 0.10 / 0.10 |
| Via hole / pad | 0.15 / 0.25 min; 0.20 hole with pad at least 0.45 has no surcharge | 0.20 / 0.45 and 0.30 / 0.60 |
| Via hole to track | 0.20 | board "min hole clearance" 0.20 |
| Copper to routed edge | 0.20 | board setting 0.25 |
| Pad gap that keeps a mask dam | 0.10 | |

### 2.3 Voltage and electrical clearance

Highest voltage on the board is VBUS: 5 V nominal. The LTC4054 datasheet warns that "high voltage transients can be generated ... such as connecting the charger input to a live power source" with ceramic bypass caps [DS], so plan for ringing up to about 2x, roughly 10 to 12 V [ASSUMED magnitude]. Everything stays in IPC-2221B's 0 to 15 V band, where the required spacing is 0.10 mm (external, uncoated, B2) and 0.13 mm (external component leads, A6) [STD]. Every class clearance here is at least 0.15 mm, so **voltage never sets a clearance on this board**. Clearances are set by crosstalk (2.5, 3.2), the land-pattern pad gaps (below) and fab yield.

Smallest pad-to-pad gaps inside footprints (measured from the board file) [CALC]:

| Footprint | Min pad gap (mm) | Nets landing there | Constraint it puts on classes |
|---|---|---|---|
| J3 FH12 FPC, U5 MMC5983MA | 0.195 | Default, PWR_3V3, GND | Their clearance must be below 0.195: 0.15 used |
| J1 USB-C | 0.200 | POWER (VBUS), USB_D, Default (CC) | POWER and USB_D clearance at most 0.20: 0.20 used |
| U8 LTC2954 | 0.244 | POWER (VSYS), Default | |
| J4 microSD | 0.250 | SD_BUS | SD_BUS at most 0.25: 0.20 used |
| U1 TPS63001 | 0.260 | SW_NODE, POWER, PWR_3V3 | SW_NODE at most 0.26: 0.20 used |
| U7 MAX-M10S (pin 11 to pins 10/12) | 0.300 | GNSS_RF | GNSS_RF at most 0.30: 0.30 used |

DRC with the new classes shows no new pad-to-pad clearance errors (section 6.2).

### 2.4 Current budget [DS unless tagged]

| Load | Current | Source |
|---|---|---|
| ESP32-S3-MINI-1U peak TX | 355 mA (802.11b, 20.5 dBm) | ESP32-S3-MINI-1 datasheet Table 6-4; Table 6-2 asks for a supply able to deliver at least 0.5 A |
| MAX-M10S | 13 mA VCC max (acquisition), 2.3 mA V_IO, inrush up to 100 mA at start-up | MAX-M10S datasheet Table 15 and note |
| Active antenna YCGO011AA (from VCC_RF) | 8 mA | Quectel datasheet; VCC_RF can source 50 mA max (MAX-M10S) |
| microSD | up to 200 mA during writes | [ASSUMED from the SD Physical Layer spec: 100 mA default speed, 200 mA high speed; not in the project datasheets] |
| BMI270, MMC5983MA (0.45 mA), LS013B7DH03 | under 2 mA together | datasheets |
| **VDD33 peak** | **about 0.58 A** | sum |
| TPS63001 output limit | 1200 mA (buck), 800 mA (boost) | TPS63001 datasheet |
| TPS63001 switch current limit | 1.6 / 1.8 / 2.0 A min/typ/max | TPS63001 datasheet |
| Charge current | 1000 V / 1.65 kohm = 606 mA | LTC4054 (I_BAT = 1000 V / R_PROG) |
| Charge LED D1 | about 3 mA | (5 V - LED) / 1 kohm |

Derived rail currents [CALC, efficiency ASSUMED 0.82 to 0.90 at 0.6 A out]:

| Net | Case | Current |
|---|---|---|
| VSYS | USB present, VSYS = 5.0 - 0.45 V diode drop = 4.55 V, eta 0.90 | 0.48 A |
| VSYS, /LiPO_positive | battery 3.7 V / 3.0 V / 2.5 V, eta 0.88 / 0.85 / 0.82 | 0.61 / 0.78 / 0.97 A |
| VBUS | charge 0.606 + system 0.48 + LED | 1.09 A |
| SW nodes (L2 current) | average = input current in boost, = output in buck | up to 1.2 A average, 2.0 A peak (switch limit) |
| L2 ripple | 2.2 uH, 1.25 to 1.5 MHz | 214 to 257 mA p-p (buck 4.2 to 3.3 V), 83 to 99 mA p-p (boost 3.0 to 3.3 V) |

### 2.5 Methods

- **Impedance and crosstalk:** a 2D quasi-static finite-volume field solver written for this job (`fieldsolve.py` in the Backplane scratch folder; numpy/scipy from KiCad's Python). It models the real cross-section: 0.035 mm copper, 0.0994 mm 3313 (Er 4.1) to the adjacent GND plane, and optionally an LPI solder mask, 10 um on copper (the stackup's value) and 25 um on bare laminate, Er 3.8 [ASSUMED mask Er and gap thickness]. Checks: it matches Hammerstad-Jensen microstrip within 0.3 to 0.6 % for 0.10 to 0.30 mm widths, and halving the grid moves the result by 0.15 %. Both "masked" and "bare" values are given; the real board is between them.
- **Current capacity:** IPC-2152 baseline chart fit (SMPS.us) at 10 C rise. The baseline assumes no nearby planes; these traces sit 0.1 mm over a plane, so real rises are lower. IPC-2221 values are shown where they help.
- **Crosstalk:** backward coefficient Kb = (Cm/C + Lm/L)/4 from the solved capacitance matrix, saturated when the coupled length exceeds t_r / (2 x 5.98 ps/mm).

Single-ended microstrip on this stackup [CALC]:

| Width (mm) | Z0 masked | Z0 bare | Delay (ps/mm) | L (nH/mm) | C (pF/mm) |
|---|---|---|---|---|---|
| 0.10 | 60.7 | 65.0 | | | |
| 0.15 | 51.1 | 54.0 | 5.98 | 0.31 | 0.117 |
| 0.16 | 49.5 | 52.3 | | | |
| 0.20 | 44.2 | 46.4 | | | |
| 0.40 | 29.1 | 30.0 | 6.17 | 0.18 | 0.212 |
| 0.60 | 21.8 | 22.3 | 6.26 | 0.14 | 0.287 |

---

## 3. Why each class has its values

### 3.1 Default (0.15 / 0.15, via 0.45/0.20)
- Highest current on any Default net is the GNSS antenna bias (8 mA) and pull-ups/LED (3 mA). 0.15 mm carries 0.2 A with a 0.5 C rise. Current is not a factor.
- 0.15 mm is a 51 ohm line (54 bare). Any fast edge on a Default net therefore runs on a near-50 ohm line with no extra effort.
- 0.15 / 0.15 is 1.7x JLC's 0.09 minimum (no surcharge, good yield) and fits through every fine-pitch land pattern on the board (smallest gap 0.195).
- Crosstalk at 0.15 mm spacing: Kb = 6.6 % saturated. For a realistic 10 mm parallel run with a 1 ns edge that is 26 mV on 3.3 V. The ESP32 input margins are VIL max 0.25 x VDD = 0.83 V and VIH min 0.75 x VDD = 2.48 V [DS]. That is about 30x margin.

Crosstalk between two 0.15 mm traces vs edge spacing (masked) [CALC]:

| Spacing (mm) | Kb (saturated NEXT) | 10 mm coupled, 1 ns edge | 20 mm coupled | FEXT, 20 mm, 1 ns |
|---|---|---|---|---|
| 0.10 | 9.9 % | 39 mV | 78 mV | 14 mV |
| 0.15 | 6.6 % | 26 mV | 52 mV | 14 mV |
| 0.20 | 4.7 % | 18 mV | 37 mV | 12 mV |
| 0.30 | 2.6 % | 10 mV | 21 mV | 9 mV |
| 0.45 | 1.4 % | 5 mV | 11 mV | 6 mV |
| 0.60 | 0.8 % | 3 mV | 7 mV | 4 mV |

### 3.2 SD_BUS (0.15 / 0.20)
- ESP32-S3 SD/MMC host clock up to 80 MHz in hardware [DS]; expect 20 to 40 MHz in firmware. Lines run U2 to U3 to J4: the pads are 12.7 to 14.3 mm apart in a straight line (16 to 19 mm Manhattan), so routed length is about 20 to 25 mm.
- With a worst-case 1 ns edge [ASSUMED; the ESP32 datasheet gives no slew rate], a line is lumped below t_r / (6 x 5.98 ps/mm) = 28 mm, and reflections only matter above t_r / (2 x 5.98) = 84 mm. **No termination and no length matching are needed.** 10 mm of mismatch is 60 ps against a 25 ns period at 40 MHz.
- The only real risk is clock crosstalk, so spacing is 0.20 instead of 0.15: Kb drops from 6.6 to 4.7 %. Clearance cannot go above 0.25 because J4's pads are 0.25 apart.

### 3.3 USB_D (0.15 w / 0.18 gap, clearance 0.20)
- The ESP32-S3 USB is Full Speed only, 12 Mbit/s [DS]. Full-speed edges are 4 to 20 ns [STD USB 2.0]. The J1 to U2 path is 34.4 mm straight, about 40 to 50 mm routed: 0.3 ns delay against 4 ns edges. The line is electrically short, so the exact impedance and length matching are not critical. It is still routed as a 90 ohm pair because doing so costs nothing, and it keeps common-mode EMI and cable reflections down.
- Pair impedance [CALC]:

| w / gap (mm) | Zdiff masked | Zdiff bare |
|---|---|---|
| 0.15 / 0.16 | 89.0 | 95.5 |
| **0.15 / 0.18** | **90.7** | **97.1** |
| 0.15 / 0.20 | 92.2 | 98.5 |
| DRC window corners: 0.16 / 0.16 and 0.14 / 0.20 | 86.5 and 95.1 | 92.6 and 101.7 |

  All are inside USB 2.0's 90 ohm +-15 % (76.5 to 103.5) [STD]. Odd-mode delay is 5.99 ps/mm.
- Clearance 0.20 equals J1's pad gap, so it is the most the connector allows.

### 3.4 GNSS_RF (0.16 / 0.30, no vias)
- u-blox: RF line must be 50 ohm, "best to use the co-planar waveguide with ground on the second layer", as short as possible, ground around it filled with GND vias [DS, MAX-M10S integration manual 4.4]. On this board the module is on the back, so "second layer" is **In2.Cu**.
- Grounded coplanar waveguide on B.Cu over In2 [CALC, masked]:

| w \ gap (mm) | 0.20 | 0.25 | **0.30** | 0.40 | 0.60 |
|---|---|---|---|---|---|
| 0.14 | | | 52.2 | | |
| **0.16** | 48.3 | 48.8 | **49.1** | 49.3 | 49.5 |
| 0.18 | 45.6 | 46.1 | 46.3 | 46.6 | 46.7 |

  Bare (no mask) at 0.16 / 0.30 is 51.8 ohm, so the built line sits between 49 and 52 ohm. With the prepreg only 0.1 mm thick, the field is held by In2: moving the coplanar GND pour from 0.30 to 0.60 mm changes Z by 0.4 ohm. The GND pour's own clearance setting therefore cannot spoil the impedance.
- 0.30 mm clearance equals the U7 pin 11 to GND pin gap, so it is the most the module footprint allows.
- **Why the exact impedance matters little here:** the path is 4.69 mm (pad centre to pad centre). That is under lambda_g/20 = 5.2 mm at 1605 MHz (lambda_g = 104.6 mm, eff. Er 3.19). A 45 or 55 ohm line of 6 mm still gives over 28.7 dB return loss and under 0.006 dB mismatch loss. Line loss is about 0.015 dB/mm, so 0.07 dB over 5 mm. The antenna has a 17 dB LNA [DS, Quectel], so by the Friis formula a 0.07 dB loss after it adds about 0.002 dB to system noise figure. The real requirements are a solid GND reference, no vias, and nothing noisy nearby (section 4.1).
- The module pad (0.8 mm wide, 17.5 ohm section) and the U.FL centre pad (1.05 mm, 14 ohm) are short capacitive steps that u-blox's own footprint imposes. They are not worth voiding In2 under them: that would leave the pads referenced to In1, 1.4 mm away.

### 3.5 POWER (VBUS, VSYS, /LiPO_positive): 0.60 / 0.20, via 0.60/0.30
- Design current 1.5 A: VBUS real worst case is 1.09 A; VSYS/battery real worst case is 0.97 A at 2.5 V; 1.5 A leaves margin. IPC-2152 1 oz outer at 10 C rise [CALC]:

| Current | Width needed |
|---|---|
| 0.93 A | 0.25 mm |
| 1.0 A | 0.29 mm |
| 1.2 A | 0.40 mm |
| 1.5 A | 0.60 mm |
| 2.0 A | 1.01 mm |

- At 0.60 mm: 5.2 C rise at 1.1 A (VBUS), 10 C at 1.5 A, 18 C at 2.0 A (TPS63001 current-limit fault on VSYS). That is acceptable for a fault.
- Drop: about 30 mm of VBUS at 1.1 A is 24.6 mohm, 27 mV. About 45 mm of battery-to-U1 path at 0.97 A is 36.9 mohm, 34 mV.
- Inner layer (0.5 oz) needs 0.78 mm for 1.1 A and 1.37 mm for 1.5 A at 10 C rise. A DRC rule forces at least 0.8 mm if POWER is ever routed on In1/In2.
- Via 0.60/0.30: one carries 1.6 A at 10 C rise (IPC-2221 external, 20 um plating = IPC-6012 class 2 minimum) and is 1.4 mohm. **Use 2 per layer change** so 2.0 A fault current is shared.
- Clearance 0.20 is 2x the IPC 0 to 15 V requirement, and is J1's pad gap.
- Neck-down floor 0.25 mm (DRC): the narrowest POWER pad is U1 VIN at 0.24 mm. 0.25 mm still carries 0.93 A at 10 C rise.

### 3.6 PWR_3V3 (VDD33): 0.40 / 0.15, via 0.45/0.20
- 0.40 mm carries 1.2 A at 10 C rise, the most the TPS63001 can deliver (buck mode). The actual 0.58 A peak gives a 2.2 C rise.
- Drop U1 to U2 (about 40 mm, 0.40 mm) at 0.58 A: 49 mohm, 29.5 mV. At 0.15 mm it would be 131 mohm, 79 mV, eating into the ESP32's 3.0 V minimum [DS]. That is why the trunk is wide even though heating is not an issue.
- Clearance 0.15: VDD33 lands on J3 and U5 pads that are 0.195 apart.
- Via 0.45/0.20 carries 1.2 A each. Put **2 vias at the U1 output** (2.4 A > 1.2 A max).
- DRC floor 0.20 mm (branches to sensors draw mA; even a full 0.20 mm trunk would only drop 59 mV). Inner layer floor 0.30 mm (0.6 A at 10 C on 0.5 oz).

### 3.7 SW_NODE (Net-(U1-L1), Net-(U1-L2)): 0.60 / 0.20, no vias
- L2 current: up to 1.2 A average (buck, max rated output) and 2.0 A peak (switch limit). 0.60 mm gives a 10 C rise at 1.5 A. L2 Isat is 3.7 A.
- TI: "use wide and short traces for the main current path ... the input capacitor, output capacitor, and the inductor should be placed as close as possible to the IC" [DS TPS63001 10.1]. These nets switch at 1.25 to 1.5 MHz with fast edges. Their copper area is the radiating antenna, so length matters more than width. U1 L1 pin to L2 centre is 5.4 mm on the current placement.
- Coupling from a 0.6 mm switch trace into a neighbouring 0.15 mm trace (mutual / victim capacitance) [CALC]: 7.0 % at 0.20 mm, 3.5 % at 0.30, 1.3 % at 0.50, 0.35 % at 1.0 mm. Clearance 0.20 is the most U1's 0.26 mm pad gap allows. **Keep other nets at least 1 mm away from switch-node copper**: that is a routing practice, not a DRC rule.
- Vias forbidden (DRC): a via adds switch-node area on other layers and couples into In2.

### 3.8 GND (0.40 / 0.15)
- GND is carried by planes; tracks are only pad-to-via stubs. A 0.40 stub is 0.18 nH/mm against 0.31 nH/mm at 0.15. A via from B.Cu to In2 is only about 0.03 nH (0.1 mm long), so **a via right at the pad beats any trace**.
- Clearance 0.15: GND lands on J3/U5 pads 0.195 apart.

### 3.9 Vias in general [CALC]

| Via (pad/drill) | Current at 10 C rise | Resistance | L, full 1.6 mm | L, B.Cu to In2 |
|---|---|---|---|---|
| 0.45 / 0.20 | 1.22 A | 2.0 mohm | 1.43 nH | 0.034 nH |
| 0.60 / 0.30 | 1.60 A | 1.4 mohm | 1.30 nH | 0.026 nH |

Both sizes are JLC no-surcharge (0.20 hole with 0.45 pad or larger) [FAB]; annular ring 0.125 and 0.15 mm.

---

## 4. Special requirements per circuit

### 4.1 GNSS RF path: U7 pin 11 to J5 pin 1, bias tee L3 (Net-(J5-In))
1. **One straight trace on B.Cu, 0.16 mm, no vias, no corners if possible.** Main path is 4.69 mm pad to pad. Keep it under lambda_g/20 = 5.2 mm. DRC caps the whole net, L3 tee included, at 7 mm.
2. **L3 (27 nH) tees directly onto the line.** Put its pad edge on the trace, stub as short as possible (about 1.1 mm between L3 and J5 pads on the current placement). At 1575 MHz, 27 nH is 267 ohm, so L3 isolates the bias circuit. Put C15 (10 nF) to GND with its own via at the pad.
3. **GND pour on B.Cu both sides at 0.30 mm** (automatic from the class clearance). In2 solid underneath, no slots. The existing rule area `AUTO_GNSS_INNER_GND_ONLY` keeps tracks off In1/In2 there.
4. **Via fence:** GND vias along both sides of the trace. Highest frequency of concern near the GNSS is ESP32 Wi-Fi up to 2.484 GHz: lambda/20 in FR4 (Er about 4.4) is **2.9 mm, the maximum pitch**. Use 1.5 to 2 mm. Via centres at least 0.53 mm from the trace edge (0.30 gap + 0.225 pad radius). Same fence around J5 and along U7's GND pads.
5. Under U7: u-blox says ground the area below the module on the top and second layer, with no signal lines crossing under it [DS]. Here that is B.Cu and In2. Rule area `AUTO_GNSS_NO_ROUTING_UNDER_MODULE` covers B.Cu; In2 stays GND.
6. **5 mm keep-off:** u-blox: "Keep at least a 5 mm distance to any RF component" from other circuits [DS]. No digital traces within 5 mm of J5, L3 or the RF trace.
7. GND stubs on any layer near the GNSS must end in a via (u-blox Figure 29) [DS].
8. Keep the ESP32's U.FL antenna cable away from the GNSS antenna and cable. 40 MHz x 40 = 1600 MHz falls inside GLONASS L1 (1598 to 1605 MHz).

### 4.2 USB-C and the USB pair
1. **Pair /USB_D+ /USB_D-:** route with `6`. DRC window: width 0.14 to 0.16, gap 0.16 to 0.20 (86 to 95 ohm), skew at most 3.8 mm. That is TI's TUSB121x high-speed limit, conservative for full speed: 3.8 mm is 23 ps against an 83 ns bit.
2. **J1 dual-row ties:** D+ is A6 and B6, D- is A7 and B7, and the B row is mirrored, so the two ties cross. Route the D+ tie on B.Cu and take the D- tie through two vias to F.Cu (or In1 if it is not a plane), under 2 mm. **Put a GND via next to each signal via** when the reference changes from In2 to In1. TI's HS guidance limits stubs to 5.08 mm.
3. **U10 USBLC6-2SC6 is flow-through:** pins 1 and 6 are both D+, pins 3 and 4 both D-. Run the trace into one pin and out of the opposite one. Never tee to it. GND pin 2: via to In2 at the pad. VBUS pin 5 to VBUS.
4. **C5/C6 (DNP):** pads sit directly on the line, no stubs.
5. **R2/R3 (0 ohm) next to U2.** The segment from R2/R3 to U2 is net `Net-(U2-USB_D+/-)`. KiCad cannot pair-route it because the name ends in `)`. Keep it under 5 mm and route both lines side by side by hand. To make it a real pair, add schematic labels such as `USB_D_MCU+` / `USB_D_MCU-` (they would still match the `USB_D` class), then press F8.
6. CC1/CC2 (Default): R5/R6 (5.1 kohm each, separate, as required) close to J1.
7. VBUS: 4 pins (A4, A9, B4, B9) joined with POWER width as soon as pad pitch allows.
8. **J1 shell `S1` is still not connected to GND** (symbol lacks the pin; open item from the previous handoff). The 4 plated shell slots float until that is fixed.

### 4.3 TPS63001 buck-boost (U1, L2, C7, C8, C9, C10, R27)
1. Hot loops as small as possible, all on B.Cu: C7 (10 uF) across VIN (pin 5) and PGND; C9/C10 (2 x 22 uF) across VOUT (pin 1) and PGND; L2 between pins 4 and 2 with the shortest SW traces (SW_NODE class, no vias).
2. TI grounding: "use a common ground node for power ground and a different one for control ground ... connect these ground nodes at any place close to one of the ground pins" [DS]. In practice: C7/C9/C10 grounds and pin 3 go to the exposed pad and its thermal vias to In2. Pin 9 (GND), pin 7 (PS/SYNC, tied low) and C8's ground (the VINA filter, R27 100 ohm + C8 100 nF) join the exposed pad with one short trace near pin 9, not through separate plane vias.
3. FB (pin 10) to VOUT at the IC, short. This is the fixed 3.3 V version.
4. Thermal: RthJA 46.8 to 48.7 C/W with the pad soldered [DS]. At 0.6 A out from 3.0 V (about 0.35 W loss, eta 0.85 [ASSUMED]) the rise is about 16 C. The footprint's 0.2 mm thermal vias tie the pad to In2.
5. Nothing else routed within 1 mm of L2/SW copper on B.Cu, and nothing under L2 on In2 except GND.

### 4.4 LTC4054 charger and power path (U9, Q1, D2, J6, C21, C22, R23)
1. Thermal: dissipation is (5.0 - 3.5 V) x 0.606 A = 0.91 W. LTC: RthJA 125 to 150 C/W on 2-layer boards, 80 C/W on a 4-layer board with 2500 mm2 copper each side [DS Tables 1 and 2]. That is a 73 to 136 C rise, so thermal regulation (about 120 C) will cut the charge current on a warm board. **Make the copper on pin 2 (GND) as large as possible and stitch it to In1/In2 with several vias.** LTC: "the PC board copper is the heat sink ... feedthrough vias to inner or backside copper layers are also useful" [DS]. Widen VCC (pin 4) and BAT (pin 3) copper too.
2. C21 (VCC bypass, at least 1 uF [DS]) at pin 4. The datasheet suggests 1.5 ohm in series with the ceramic to tame hot-plug ringing, a schematic option if ringing shows up.
3. R23 (PROG) at pin 5, short. PROG sets and monitors the charge current.
4. The battery path J6 to Q1 to VSYS to U1 is POWER class. Route it along the bottom of the board (see 4.5).
5. Known open item: 606 mA charge plus about 0.48 A system load is 1.09 A from VBUS, above a default USB port's 500 mA. That is a schematic decision (R23), not a routing one.

### 4.5 Magnetometer U5 (MMC5983MA) keep-away
MEMSIC: "Provide adequate separation distance to current carrying traces. Do not route current carrying traces under the sensor or on the other side of the PCB opposite to the device" [DS]. Sensor noise is 0.4 mG RMS [DS].

Field at the sensor from a current I at distance r [CALC; 1 mG = 0.1 uT; heading error against a 20 uT horizontal Earth field ASSUMED, which varies with location]:

| Current | r | Return current spread out (single wire) | Return directly under the trace (In2 image, 0.23 mm) |
|---|---|---|---|
| 0.355 A (ESP32 Wi-Fi burst) | 20 mm | 35 mG (10 deg) | 0.42 mG (0.12 deg) |
| 0.606 A (charging) | 30 mm | 40 mG (11 deg) | 0.31 mG (0.09 deg) |
| 0.93 A (battery at low charge) | 30 mm | 62 mG (17 deg) | 0.48 mG (0.14 deg) |

Distance for the field to fall below the 0.4 mG noise floor when the return runs directly under the trace: **20 mm at 0.355 A, 33 mm at 0.93 A** (1 mG: 13 mm and 21 mm).

The gap between the two columns is the whole point. Constant (DC) offsets are removed by hard-iron calibration, but changing currents (Wi-Fi bursts, charge start/stop, SD writes) are not. At low frequency the return current spreads through the plane along the straight line between its two ground connections, so:

1. **Route every high-current supply along the most direct line between source and load, over unbroken In2**, so its DC return lies under it.
2. **The VDD33 trunk U1 to U2 must reach U2 pin 3 from the south-east (from U1)**, never around the top-left. U2 pin 3 is only 20.0 mm from U5.
3. **POWER and SW_NODE copper: keep at least 33 mm from U5 on every layer.** Current placement already gives U1 45.6 mm, L2 49.5, J1 59.0, J6 53.8, U9 55.4, Q1 60.3, D2 55.0. So run the battery path along the bottom edge, not up the left side past SW1/SW2/J2.
4. DRC forbids POWER and SW_NODE copper over U5's courtyard on any layer. This was tested: a VSYS track on F.Cu over the back-side U5 is flagged. The 33 mm distance itself cannot be expressed without a rule area. To enforce it, draw a rule area named `MAG_KEEPOUT` (no keep-out boxes ticked) and add the rule shown in section 6.1.
5. VDD33 and GND branches to U5/U6 carry only mA and are fine.
6. Mechanical (not routing): no battery, speaker, magnet or ferrous screw over or behind U5 [DS].
7. Firmware: sample the magnetometer when the radio is idle, and use SET/RESET.

### 4.6 microSD (J4) and its ESD array (U3 TPD6E05U06)
1. SD_BUS class. Routed length about 20 to 25 mm, under the 28 mm lumped limit even with 1 ns edges. **No termination or length matching needed** (3.2).
2. TI: "The optimum placement is as close to the connector as possible ... keeping any unprotected traces away from the protected traces which are between the TVS and the connector. Route the protected traces as straight as possible ... rounded corners" [DS]. Route flow-through on U3's pads; U3 GND pins 5 and 10 get vias to In2 at the pads.
3. Keep FSPICLK at least 0.30 mm (2.6 % Kb) from other lines wherever it runs parallel for over 10 mm.
4. Pull-ups R7, R8, R10, R13, R14, R15 near J4; C16/C17 at J4 VDD (pin 4).
5. If 40 MHz proves marginal, lower the ESP32 GPIO drive strength in firmware or run at 20 MHz before adding parts.

### 4.7 ESD parts in general (U10, U3)
ESD current is IEC 61000-4-2 at 8 kV contact: 30 A first peak, 0.8 ns rise [STD]. The GND connection inductance adds L x di/dt to the clamp voltage [CALC]: 0.03 nH (via at the pad, B.Cu to In2) adds 1.1 V; 0.3 nH (1 mm of trace) adds 11 V; 1 nH adds 38 V. **Each ESD GND pin gets its own via to In2 directly at the pad, no trace.**

### 4.8 Display FPC J3 (FH12, 0.5 mm pitch) and decoupling C26, C27, C28
- Signals are Default class: SCLK max 1.1 MHz [DS LS013B7DH03], so there are no SI concerns. Fan out at 0.15 mm.
- VDD33 into pins 6/7/8: neck to 0.20 at the 0.305 mm pads. C26/C27 (1 uF on VDDA/VDD) and C28 (100 nF on DISP) as recommended by Sharp, within 2 mm.

### 4.9 I2C (SDA, SCL), sensors U5/U6
- The MMC5983MA limits the bus to 400 kHz (fast mode) [DS]. With 2.2 kohm pull-ups the bus may have 161 pF and still meet the 300 ns rise time [CALC from STD I2C]. Traces add 0.117 pF/mm, so **length is not a constraint**. Default class.
- Keep SDA/SCL out of the switch-node area. Pull-ups R11/R12 anywhere on the bus.

### 4.10 Decoupling (all ICs)
- Each capacitor within 2 mm of its pin, with a via to In2 **at the capacitor's GND pad** (0.034 nH) and the supply via (if any) at the supply pad.
- ESP32 pin 3: C1 22 uF and C2 100 nF. EN: R4 10k and C4 1 uF near pin 45. GNSS: C24 10 uF and C25 100 nF about 3 mm from U7 VCC/V_IO (already placed).

### 4.11 Planes, layers, stitching
- **In2.Cu: solid GND, never cut.** It is the reference for every B.Cu impedance, the u-blox "second layer" ground, and the DC return path that protects the magnetometer.
- **In1.Cu: recommended solid GND as well.** Power is carried as POWER/PWR_3V3 traces on the outer layers, so no power plane is needed. Then F.Cu has the same impedances as B.Cu. If In1 must carry routing: never under the GNSS block (rule area exists), never under L2/U1, never under U5, and respect the inner-layer width floors (POWER 0.8 mm, PWR_3V3 0.3 mm).
- GND pours on B.Cu and F.Cu stitched to the planes. Stitching pitch: at most 2.9 mm (lambda/20 at 2.484 GHz) around the GNSS block and along the board edges; about 5 mm elsewhere.
- Suggested zone settings: clearance 0.20, minimum width 0.15, thermal relief gap 0.25 / spoke 0.25 on SMD pads, solid connection for vias and exposed pads.

### 4.12 Everything else (Default class, nothing special)
UART RXD0/TXD0 (GNSS, 9600 to 115200 baud), JTAG header J2, buttons SW1 to SW5 and their RC networks, encoder U4 (A/B with 10k/10n filters), LTC2954 PB/INT/KILL/PDT, TIMEPULSE (IO34), CHRG LED. All are slow or static. Keep UART/TIMEPULSE outside the GNSS rule areas, and keep KILL (IO16, 100k pull-up) away from switch-node copper: a glitch there powers the board off.

---

## 5. Length and geometry requirements (summary)

| Net(s) | Requirement | Enforced by |
|---|---|---|
| Net-(J5-In) | Main path at most 5.2 mm (lambda_g/20 at 1605 MHz), currently 4.69; total with L3 tee at most 7 mm; 0.14 to 0.18 mm wide; B.Cu only; no vias; GND fence at most 2.9 mm pitch | DRC (length, width, no via); fence manual |
| /USB_D+ /USB_D- | 0.14 to 0.16 w, 0.16 to 0.20 gap; skew at most 3.8 mm; J1 tie stubs under 2 mm; flow-through U10; electrical length non-critical (FS critical length is over 300 mm) | DRC (width, gap, skew) |
| Net-(U2-USB_D+/-) | Under 5 mm, side by side, by hand | manual |
| Net-(U1-L1/L2) | As short as possible (U1 pin to L2 pad), no vias, other nets at least 1 mm away | DRC (no via, width floor) |
| SD_BUS | Under about 28 mm (lumped at 1 ns), currently 20 to 25 mm; no matching; CLK at least 0.30 from neighbours over 10 mm of parallel run | class clearance 0.20; rest manual |
| VDD33 trunk | Direct U1 to U2 path from the south-east; drop about 30 mV at 0.4 mm | DRC width floor; path manual |
| POWER nets | At least 33 mm from U5; never over U5 | DRC (over U5); distance manual or MAG_KEEPOUT |
| Decoupling / ESD GND | Cap within 2 mm of pin; GND via at the pad | manual |

---

## 6. Custom DRC rules (`Azimuth.kicad_dru`)

### 6.1 Rules

| Rule name | What it does |
|---|---|
| GNSS_RF no vias | Forbids vias on Net-(J5-In) |
| GNSS_RF width 0.14-0.18 mm | 52.2 to 46.3 ohm window |
| GNSS_RF total length <= 7 mm | Catches detours and meanders |
| SW_NODE no vias | Forbids vias on the switch nodes |
| SW_NODE width | Floor 0.24 mm (U1 pad width) |
| POWER outer width / inner width | Floor 0.25 mm outer, 0.8 mm inner |
| PWR_3V3 outer width / inner width | Floor 0.20 mm outer, 0.30 mm inner |
| USB_D pair geometry | Width 0.14 to 0.16, gap 0.16 to 0.20, skew at most 3.8 mm |
| No high-current copper over magnetometer U5 | No POWER/SW_NODE track, via or zone over U5's courtyard on any layer |

Optional rule for the full 33 mm magnetometer distance, after drawing a rule area named `MAG_KEEPOUT` around U5 (no keep-out boxes ticked):

```
(rule "Keep high current away from magnetometer"
	(condition "(A.hasNetclass('POWER') || A.hasNetclass('SW_NODE')) && A.intersectsArea('MAG_KEEPOUT')")
	(constraint disallow track via zone))
```

### 6.2 Verification done
- `kicad-cli pcb drc` on the real project before and after the change gives an identical result: 0 clearance errors, the same 272 unrouted connections, and only the pre-existing silkscreen (169), courtyard (22) and text-thickness (4) warnings. The new clearances create no pad-to-pad conflicts, including J1's 0.200 mm and U7's 0.300 mm gaps.
- Rule test on a scratch copy with deliberately bad copper. Every rule fired:
  - a via on the RF net
  - a via on the L1 switch node
  - VSYS on F.Cu over the back-side U5
  - VBUS 0.2 mm on F.Cu
  - VBUS 0.6 mm on In1
  - VDD33 0.15 mm
  - a USB pair at 0.30 mm
  - the RF net 0.30 mm wide and 12.6 mm long
- KiCad Python confirms all 56 connected nets resolve to the intended classes.

---

## 7. Assumptions, limits and open items

| Item | Status |
|---|---|
| Solder mask model (Er 3.8, 10 um on copper, 25 um on laminate) | [ASSUMED]; masked and bare values are both given, and every chosen geometry meets its target in both cases. For a certified number, order JLC impedance control on JLC04161H-3313 and compare with their calculator |
| Trace etch profile | Modeled rectangular; JLC's trapezoid etch raises Z by a few percent, inside the windows above |
| ESP32 GPIO edge rate | [ASSUMED] 1 ns worst case (not in the datasheet); conclusions hold for slower edges |
| TPS63001 efficiency 0.82 to 0.90 | [ASSUMED] for input-current estimates; worst case is bounded by the 2.0 A switch limit regardless |
| microSD 200 mA | [ASSUMED] from the SD spec, not in project datasheets |
| Earth horizontal field 20 uT | [ASSUMED]; scale the heading errors in 4.5 for your latitude |
| IPC-2152 fit | Baseline with no planes: conservative for traces 0.1 mm over a plane |
| Via plating 20 um | IPC-6012 class 2 minimum; JLC's actual plating not verified |
| R23 charge current (606 mA + load above 500 mA USB default) | Open schematic decision |
| J1 S1 shell pin | Still missing in the symbol, so the shell is unconnected |
| Net-(U2-USB_D+/-) not a KiCad diff pair | Optional schematic labels, see 4.2 |
| In1 usage | Recommendation: GND plane; your call |
