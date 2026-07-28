# Lumos-AI-
# ASL Gloves — EasyEDA Schematic Guide (Beginner Friendly)

This is your step-by-step plan for building the schematic in EasyEDA, part by part, wire by wire. Follow the sections in order — each one builds on the last.

**The big idea:** your custom PCB only needs to hold the *brain* and *power supply*. The servos and flex sensors live off-board (on the fingers/knuckles) and connect back with loose wires through simple 2-pin headers. This means you do **not** need to design any servo connectors — the PCA9685 module already has its own built-in plug-in slots for all 7 servos.

---

## Part 1 — Find the right parts in EasyEDA

Open EasyEDA → Schematic Editor → use the search bar (top left, magnifying glass icon). Search these exact terms:

| Component | Search this in EasyEDA | What to look for |
|---|---|---|
| ESP32 Dev Module | `ESP32 DEVKIT V1 DOIT` | 30-pin version. If your physical board has 38 pins instead, search `ESP32-DEVKITC-32E` instead. Count the pins on your actual board first (15 per side vs 19 per side) so you pick the matching footprint. |
| MPU6050 | `GY-521(MPU6050)` | Small 4-pin breakout (VCC, GND, SCL, SDA) |
| PCA9685 | `PCA9685` | Pick the breakout **module** result (has a picture of a small board with pin headers), not a bare chip |
| LM2596 buck converter | `LM2596 DC-DC MODULE` | 4-pin module (IN+, IN−, OUT+, OUT−) |
| AMS1117 3.3V regulator | `AMS1117-3.3` | Small 3-pin part (VIN, GND, VOUT) |
| Resistors (47kΩ ×5, 100Ω ×1) | `Resistor` | Generic resistor symbol, just change the value field after placing |
| Capacitors (1000µF ×2) | `Capacitor Electrolytic` | Generic electrolytic cap symbol, set value to 1000µF |
| Pin headers (for wires) | `Header 2.54 1x2` | Generic 2-pin, 2.54mm pitch — matches your jumper wires |

You'll place **6 headers** total: 1 for power-in, 5 for the flex sensors (one per finger).

---

## Part 2 — What actually sits on your PCB

**On the board (placed as parts):** ESP32, MPU6050, PCA9685, LM2596, AMS1117, 6 resistors, 2 capacitors, 6 pin headers.

**Off the board (connected only by loose wires):**
- 5× flex sensors → each wires into one of your 5 flex headers
- 7× servos (5× SG90 + 2× MG90S) → these plug straight into the PCA9685 module's own built-in header slots. You don't wire them to your custom PCB at all — just to the PCA9685.
- USB breakout → wires into your single power-in header (only 2 of its 4 pins are used: 5V and GND)

---

## Part 3 — Build the power section first

This is the foundation everything else plugs into.

1. Place the **2-pin header** for power-in. Label its two pins `PWR_IN_5V` and `PWR_IN_GND`.
2. Place **LM2596 module**. Wire:
   - `IN+` ← `PWR_IN_5V`
   - `IN−` ← `PWR_IN_GND`
   - `OUT+` → this becomes your main rail — name the wire **`5V_MAIN`**
   - `OUT−` → name the wire **`GND`** (this is your common ground — you'll reuse this net name everywhere)
3. Place a **1000µF capacitor** across `5V_MAIN` and `GND`, right after the LM2596 output. This smooths out the current spikes servos cause when they move.
4. Place the **AMS1117-3.3**. Wire:
   - `VIN` ← `5V_MAIN`
   - `GND` ← `GND`
   - `VOUT` → name this wire **`3V3_MAIN`**
5. Place the second **1000µF capacitor** across `3V3_MAIN` and `GND`.
6. **Before powering anything else**, plan to turn the LM2596's onboard trimpot (small blue screw) until it outputs exactly **5.0V**, checked with a multimeter, before you plug in the ESP32 or servos.

Why the AMS1117 at all, if the ESP32 already makes its own 3.3V? Because the MPU6050 and your flex-sensor dividers need a *dedicated* clean 3.3V source, so their tiny readings aren't affected by the ESP32's own current draw — and because your flex sensors are read on the ESP32's ADC pins, which top out at 3.3V. Keeping them on the AMS1117's own 3.3V protects those pins.

---

## Part 4 — Place the ESP32 in the center

Drop the ESP32 module in the middle of your sheet — everything else connects to it.

| ESP32 pin | Connects to | Net name |
|---|---|---|
| `5V` / `VIN` | LM2596 output | `5V_MAIN` |
| `GND` (any) | Common ground | `GND` |
| `GPIO21` | MPU6050 SDA + PCA9685 SDA | `SDA` |
| `GPIO22` | MPU6050 SCL + PCA9685 SCL | `SCL` |
| `GPIO32` | Flex sensor 1 junction | `FLEX1_SIG` |
| `GPIO33` | Flex sensor 2 junction | `FLEX2_SIG` |
| `GPIO34` | Flex sensor 3 junction | `FLEX3_SIG` |
| `GPIO35` | Flex sensor 4 junction | `FLEX4_SIG` |
| `GPIO36` | Flex sensor 5 junction | `FLEX5_SIG` |

GPIO32–36 are used because they're all on ADC1, which stays accurate even while WiFi/Bluetooth is running (ADC2 pins don't).

---

## Part 5 — Wire the MPU6050

Just 4 wires:

| MPU6050 pin | Connects to |
|---|---|
| VCC | `3V3_MAIN` |
| GND | `GND` |
| SCL | `SCL` |
| SDA | `SDA` |

No extra resistors needed — the GY-521 breakout already has pull-up resistors built in.

---

## Part 6 — Wire the PCA9685

| PCA9685 pin | Connects to |
|---|---|
| VCC (logic) | `3V3_MAIN` |
| GND | `GND` |
| SCL | `SCL` |
| SDA | `SDA` |
| V+ (servo power) | `5V_MAIN` |
| GND (servo power) | `GND` |

That's it for your schematic. The 16 servo-channel header slots are already built into the PCA9685 module — when it arrives, you plug your 7 servos directly into its own headers with jumper wires. Nothing extra to design.

---

## Part 7 — Wire the 5 flex sensor headers

Each flex sensor is a 2-terminal variable resistor with no polarity — so each finger needs its own tiny voltage-divider circuit. Do this 5 times (F1 through F5):

For flex sensor 1:
1. Header pin A → `3V3_MAIN`
2. Header pin B → this is the **junction** — it connects to *two* things: `GPIO32` on the ESP32, and one leg of a 47kΩ resistor
3. The 47kΩ resistor's other leg → `GND`

Repeat for F2→GPIO33, F3→GPIO34, F4→GPIO35, F5→GPIO36, each with its own 47kΩ resistor.

**Why this works:** as the flex sensor bends, its resistance rises. Since it's paired with a fixed 47kΩ resistor, the voltage at the junction shifts predictably, and the ESP32 reads that shift on its ADC pin.

Your leftover **100Ω resistor** isn't required for the core circuit — it's commonly kept aside for an optional power-status LED later. Skip it for now if you're not adding an LED.

---

## Part 8 — Double-check your net names

Before converting to PCB, click through your schematic and confirm these net (wire) names are consistent everywhere they appear — a single typo (e.g. `GND` vs `Gnd`) makes EasyEDA treat them as two different, unconnected nets:

`5V_MAIN`, `3V3_MAIN`, `GND`, `SDA`, `SCL`, `FLEX1_SIG`...`FLEX5_SIG`

---

## Part 9 — Convert to PCB and get clean autoroute traces

1. Click **Convert to PCB** (top toolbar).
2. Drag parts into roughly the same physical layout you'll actually use on the wrist: power section (LM2596, AMS1117, caps) on one side, ESP32 in the middle, MPU6050 nearby, PCA9685 and the 6 headers near the board edge (so wires can exit easily).
3. Before routing, open **Design Rules** (Design → Design Rule Manager, or the rules icon):
   - Set the **default trace width** to `0.3mm` (12mil) — fine for all the low-current signal wires (I2C, ADC).
   - Add a **separate rule for power nets**: select `5V_MAIN`, `3V3_MAIN`, and `GND`, and set their trace width to `0.6–0.8mm` (24–32mil). These carry the servo current, so they need to be thicker.
4. Run **Route → Autorouter**. It will auto-connect using the widths you just set.
5. Optional but recommended: draw a **copper pour** (Route → Copper Area) over an empty area of the bottom layer and assign it to the `GND` net. This gives the ground return path extra room and helps with servo noise.
6. Run **DRC** (Design Rule Check) and fix anything it flags before ordering.

---

## Part 10 — Final checklist before you order the PCB

- [ ] LM2596 trimpot will be set to 5.0V before first power-up
- [ ] ESP32 footprint pin count matches your physical board (30-pin vs 38-pin)
- [ ] All 6 header pin pitches are 2.54mm (matches your jumper wires)
- [ ] Net names are typo-free and consistent
- [ ] Power nets are set to the wider trace width before autorouting
- [ ] DRC passes with zero errors

Once this checks out, you're ready to export Gerbers and order your board.
