# Optical Power Meter — Complete Implementation Guide

## 1. Design Summary & Calculations

| Parameter | Value |
|---|---|
| Responsivity (ℜ) | 0.6 A/W |
| Incident Optical Power (P) | 0.25 mW |
| Photocurrent (I_pd = ℜ × P) | **150 µA** |
| Feedback Resistor (R_f) | **18 KΩ** |
| Bandwidth / Frequency (f) | 1 KHz |
| Feedback Capacitance (C_f = 1/(2π × f × R_f)) | **≈ 8.84 nF → use 8 nF** |
| C_f implementation | **4.7 nF ∥ 3.3 nF = 8 nF** |
| Expected Output Voltage (V_out = I_pd × R_f) | **2.7 V** |

> [!NOTE]
> The transimpedance amplifier (TIA) converts the photodiode current into a proportional voltage:  
> **V_out = I_pd × R_f = 150 µA × 18 KΩ = 2.7 V**  
> This is within the ESP32 ADC range (0–3.3 V) ✅

---

## 2. Components List

| # | Component | Quantity | Notes |
|---|---|---|---|
| 1 | ESP32 DevKit (30-pin or 38-pin) | 1 | Any variant works |
| 2 | LM358P Dual Op-Amp (DIP-8) | 1 | Using only Op-Amp A |
| 3 | Photodiode (e.g., BPW34) | 1 | Silicon PIN photodiode |
| 4 | 18 KΩ Resistor (1/4W) | 1 | Feedback resistor R_f |
| 5 | 4.7 nF Ceramic Capacitor | 1 | Part of C_f |
| 6 | 3.3 nF Ceramic Capacitor | 1 | Part of C_f |
| 7 | 16×2 LCD with I2C Backpack (PCF8574) | 1 | Common I2C address: 0x27 or 0x3F |
| 8 | Laser Module (5V, 650nm red) | 1 | Light source |
| 9 | Breadboard (full-size 830 tie-point) | 1 | — |
| 10 | Jumper Wires (M-M, M-F) | ~20 | — |
| 11 | USB Cable (Micro-USB or Type-C) | 1 | To power and program ESP32 |

---

## 3. LM358P Pinout Reference (DIP-8)

```
        ┌───── ─────┐
  OUT_A │1         8│ VCC (+5V)
   IN-A │2         7│ OUT_B  (unused)
   IN+A │3         6│ IN-B   (unused)
   GND  │4         5│ IN+B   (unused)
        └───────────┘
```

| Pin | Name | Connection |
|-----|------|------------|
| 1 | Output A | → R_f feedback + ESP32 ADC pin |
| 2 | Inverting Input (−) A | ← Photodiode cathode + R_f + C_f |
| 3 | Non-Inverting Input (+) A | → GND |
| 4 | GND (V−) | → GND rail |
| 8 | VCC (V+) | → +5V rail |
| 5, 6, 7 | Op-Amp B (unused) | Leave unconnected |

---

## 4. Circuit Schematic (Text Diagram)

```
                         R_f (18KΩ)
                    ┌────/\/\/────┐
                    │             │
                    │   C_f (8nF) │
                    │  ┌───||───┐ │
                    │  │        │ │
                    ▼  ▼        │ │
  Photodiode       ┌──────┐    │ │
  (Anode)──GND     │      │    │ │
  (Cathode)────────┤ IN−  │    │ │         ┌──────────┐
                   │      ├────┘─┘────────►│ GPIO 34  │
        GND───────┤ IN+  │  OUT_A         │  ESP32   │
                   │      │                │          │
        +5V───────┤ VCC  │                │ GPIO 21──┤──► SDA (LCD)
                   │      │                │ GPIO 22──┤──► SCL (LCD)
        GND───────┤ GND  │                │     3.3V─┤──► (if needed)
                   └──────┘                │      GND─┤──► GND rail
                   LM358P                  └──────────┘

  Laser Module:
    VCC → +5V rail
    GND → GND rail
```

---

## 5. Step-by-Step Breadboard Wiring

### Step 5.1 — Set Up Power Rails

1. Place the **ESP32** straddling the center channel of the breadboard (pins on both sides).
2. Connect **ESP32 VIN (5V)** pin → **+ (positive) rail** of the breadboard (this gives 5V from USB).
3. Connect **ESP32 GND** pin → **− (negative) rail** of the breadboard.
4. If your breadboard has two halves, bridge both + rails together and both − rails together.

> [!IMPORTANT]
> The ESP32 **VIN** pin outputs ~5V when powered via USB. Use this for the LM358P VCC and the LCD VCC. The ESP32 GPIOs are 3.3V logic — the LM358P output at 2.7V is safe for direct connection.

---

### Step 5.2 — Place the LM358P

1. Place the **LM358P** chip across the center channel of the breadboard (DIP-8 straddles the gap).
2. Orient it so **Pin 1** (marked by a dot or notch) is at the **top-left**.

**Make these connections:**

| LM358P Pin | Connect To | Wire Color (suggested) |
|---|---|---|
| Pin 8 (VCC) | **+ rail (5V)** | Red |
| Pin 4 (GND) | **− rail (GND)** | Black |
| Pin 3 (IN+) | **− rail (GND)** | Black |

---

### Step 5.3 — Wire the Feedback Network (R_f and C_f)

1. **18 KΩ resistor (R_f):** Insert one leg into the row of **Pin 2 (IN−)** and the other leg into the row of **Pin 1 (OUT_A)**.
2. **Capacitors in parallel (C_f = 4.7 nF + 3.3 nF):**
   - Insert the **4.7 nF capacitor**: one leg in the row of **Pin 2**, other leg in the row of **Pin 1** (same rows as R_f — this puts it in parallel).
   - Insert the **3.3 nF capacitor**: one leg in the row of **Pin 2**, other leg in the row of **Pin 1** (same rows again — now all three are in parallel).

```
Pin 2 (IN−) row ◄──── R_f (18KΩ) ────► Pin 1 (OUT_A) row
                ◄──── C1 (4.7nF) ─────►
                ◄──── C2 (3.3nF) ─────►
```

> [!TIP]
> All three components (R_f, C1, C2) share the same two breadboard rows — this automatically puts them in parallel.

---

### Step 5.4 — Connect the Photodiode

1. Identify the **anode (+)** and **cathode (−)** of your photodiode:
   - The **cathode** is usually the shorter leg, or the leg near the flat edge of the package.
   - For **BPW34**: the cathode is marked with a bar/band on the body.

2. Connect the **photodiode anode (+)** → **GND rail (−)**.
3. Connect the **photodiode cathode (−)** → **Pin 2 (IN−) row** of the LM358P.

> [!WARNING]
> **Getting the photodiode polarity wrong will give zero or negative output.** In this TIA configuration, the photodiode operates in **photoconductive mode** (reverse-biased by the virtual ground). Current flows from cathode into the inverting input, producing a positive output voltage.

---

### Step 5.5 — Connect LM358P Output to ESP32

1. Run a jumper wire from the **Pin 1 (OUT_A) row** of the LM358P → **ESP32 GPIO 34**.

> [!NOTE]
> **GPIO 34** is an ADC1 channel on the ESP32 (input-only pin, no internal pull-up). It is the recommended pin for analog readings because it doesn't conflict with Wi-Fi.  
> Alternatives: GPIO 35, 36, or 39 (all ADC1, input-only).

---

### Step 5.6 — Connect the I2C LCD (16×2)

The LCD module with I2C backpack has **4 pins**:

| LCD Pin | Connect To | ESP32 Pin |
|---|---|---|
| **VCC** | + rail (5V) | — |
| **GND** | − rail (GND) | — |
| **SDA** | ESP32 **GPIO 21** | GPIO 21 |
| **SCL** | ESP32 **GPIO 22** | GPIO 22 |

> [!NOTE]
> GPIO 21 and GPIO 22 are the default I2C pins on ESP32. The I2C backpack (PCF8574) typically has address **0x27**. If the LCD doesn't display, try **0x3F**. You can run an I2C scanner sketch to find the correct address.

---

### Step 5.7 — Connect the Laser Module

| Laser Pin | Connect To |
|---|---|
| **VCC / +** | + rail (5V) |
| **GND / −** | − rail (GND) |

> [!CAUTION]
> **Never look directly into the laser beam!** Always point the laser at the photodiode or a safe target. Even low-power laser modules can damage your eyes.

Position the laser module so it points **directly at the active area** of the photodiode. You can use a small clamp, tape, or a 3D-printed holder to keep it aligned.

---

### Step 5.8 — Final Connection Summary

```
┌─────────────────────────────────────────────────────────┐
│                    BREADBOARD LAYOUT                     │
│                                                         │
│  + RAIL (5V) ◄── ESP32 VIN                              │
│  − RAIL (GND) ◄── ESP32 GND                             │
│                                                         │
│  LM358P (DIP-8):                                        │
│    Pin 8 (VCC) → + rail                                 │
│    Pin 4 (GND) → − rail                                 │
│    Pin 3 (IN+) → − rail (GND)                           │
│    Pin 2 (IN−) ← Photodiode cathode                     │
│    Pin 2 ↔ Pin 1: R_f (18KΩ) in parallel                │
│    Pin 2 ↔ Pin 1: C1 (4.7nF) in parallel                │
│    Pin 2 ↔ Pin 1: C2 (3.3nF) in parallel                │
│    Pin 1 (OUT) → ESP32 GPIO 34                          │
│                                                         │
│  Photodiode:                                            │
│    Anode (+) → − rail (GND)                              │
│    Cathode (−) → LM358P Pin 2                            │
│                                                         │
│  I2C LCD:                                               │
│    VCC → + rail | GND → − rail                          │
│    SDA → ESP32 GPIO 21 | SCL → ESP32 GPIO 22            │
│                                                         │
│  Laser Module:                                          │
│    VCC → + rail | GND → − rail                          │
└─────────────────────────────────────────────────────────┘
```

---

## 6. ESP32 Arduino Code

### 6.1 — Library Installation (Arduino IDE)

1. Open **Arduino IDE** → **Tools** → **Board** → **Board Manager** → Search **"ESP32"** → Install **"esp32 by Espressif Systems"**.
2. Go to **Sketch** → **Include Library** → **Manage Libraries** → Search **"LiquidCrystal I2C"** → Install **"LiquidCrystal I2C by Frank de Brabander"**.
3. Select your board: **Tools** → **Board** → **ESP32 Dev Module**.
4. Select the correct **COM port**.

### 6.2 — Complete Code

```cpp
/*
 * ============================================================
 *  OPTICAL POWER METER — ESP32 + LM358P TIA + I2C LCD
 * ============================================================
 *  
 *  Circuit: Photodiode → LM358P (TIA, Rf=18KΩ) → ESP32 ADC
 *  Display: 16x2 I2C LCD (PCF8574, addr 0x27)
 *  
 *  Responsivity (ℜ) = 0.6 A/W
 *  Rf = 18 KΩ
 *  Vout = Ipd × Rf
 *  P_optical = Vout / (Rf × ℜ)
 *  P_dBm = 10 × log10(P_optical / 1mW)
 * ============================================================
 */

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// ──────────── Pin Definitions ────────────
#define ADC_PIN         34      // GPIO 34 (ADC1_CH6) — TIA output
#define SDA_PIN         21      // I2C SDA (default)
#define SCL_PIN         22      // I2C SCL (default)

// ──────────── Circuit Parameters ────────────
#define RESPONSIVITY    0.6     // Photodiode responsivity (A/W)
#define R_FEEDBACK      18000.0 // Feedback resistor (Ω) = 18 KΩ
#define ADC_RESOLUTION  4095.0  // ESP32 12-bit ADC (0–4095)
#define ADC_REF_VOLTAGE 3.3     // ESP32 ADC reference voltage (V)
#define NUM_SAMPLES     64      // Number of ADC samples to average

// ──────────── LCD Setup ────────────
// Common I2C addresses: 0x27 or 0x3F
// If LCD doesn't work with 0x27, try 0x3F
LiquidCrystal_I2C lcd(0x27, 16, 2);

// ──────────── Custom Characters ────────────
// Custom "μ" (micro) character for µW display
byte microChar[8] = {
  0b00000,
  0b00000,
  0b10001,
  0b10001,
  0b10001,
  0b11011,
  0b10000,
  0b10000
};

// Custom "dB" icon (small bar graph)
byte dBChar[8] = {
  0b11100,
  0b10100,
  0b11100,
  0b00000,
  0b00111,
  0b00101,
  0b00111,
  0b00000
};

void setup() {
  // Initialize Serial Monitor for debugging
  Serial.begin(115200);
  delay(500);
  Serial.println("================================");
  Serial.println(" Optical Power Meter — Starting ");
  Serial.println("================================");

  // Configure ADC
  analogReadResolution(12);           // 12-bit resolution (0–4095)
  analogSetAttenuation(ADC_11db);     // Full range: 0–3.3V
  pinMode(ADC_PIN, INPUT);

  // Initialize I2C and LCD
  Wire.begin(SDA_PIN, SCL_PIN);
  lcd.init();
  lcd.backlight();

  // Create custom characters
  lcd.createChar(0, microChar);   // μ character at position 0
  lcd.createChar(1, dBChar);      // dB icon at position 1

  // Splash screen
  lcd.setCursor(0, 0);
  lcd.print("  Optical Power ");
  lcd.setCursor(0, 1);
  lcd.print("     Meter      ");
  delay(2000);
  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print("Rf=18K  R=0.6A/W");
  lcd.setCursor(0, 1);
  lcd.print("Cf=8nF  f=1KHz  ");
  delay(2000);
  lcd.clear();
}

void loop() {
  // ──── Step 1: Read ADC with averaging ────
  long adcSum = 0;
  for (int i = 0; i < NUM_SAMPLES; i++) {
    adcSum += analogRead(ADC_PIN);
    delayMicroseconds(100);
  }
  float adcAvg = (float)adcSum / NUM_SAMPLES;

  // ──── Step 2: Convert ADC to voltage ────
  float voltage = (adcAvg / ADC_RESOLUTION) * ADC_REF_VOLTAGE;

  // ──── Step 3: Calculate photocurrent ────
  // Vout = Ipd × Rf  →  Ipd = Vout / Rf
  float Ipd = voltage / R_FEEDBACK;           // in Amperes
  float Ipd_uA = Ipd * 1e6;                   // in µA

  // ──── Step 4: Calculate optical power ────
  // Ipd = ℜ × P_optical  →  P_optical = Ipd / ℜ
  float P_optical = Ipd / RESPONSIVITY;        // in Watts
  float P_mW = P_optical * 1000.0;             // in mW
  float P_uW = P_optical * 1e6;                // in µW

  // ──── Step 5: Calculate power in dBm ────
  // P_dBm = 10 × log10(P_optical / 1mW)
  // P_dBm = 10 × log10(P_mW)
  float P_dBm = -999.0;  // Default for zero power
  if (P_mW > 0.0001) {   // Avoid log(0)
    P_dBm = 10.0 * log10(P_mW);
  }

  // ──── Step 6: Display on LCD ────
  lcd.setCursor(0, 0);
  // Line 1: Optical Power in dBm
  lcd.print("Power:          ");  // Clear line
  lcd.setCursor(7, 0);
  if (P_dBm <= -999.0) {
    lcd.print("--- dBm ");
  } else {
    lcd.print(P_dBm, 2);
    lcd.print(" dBm");
  }

  lcd.setCursor(0, 1);
  // Line 2: Optical Power in mW or µW
  if (P_mW >= 0.01) {
    lcd.print("       ");
    lcd.setCursor(0, 1);
    lcd.print(P_mW, 4);
    lcd.print(" mW     ");
  } else {
    lcd.print("       ");
    lcd.setCursor(0, 1);
    lcd.print(P_uW, 2);
    lcd.print(" ");
    lcd.write(byte(0));  // µ character
    lcd.print("W      ");
  }

  // ──── Step 7: Print to Serial Monitor ────
  Serial.println("────────────────────────────────");
  Serial.print("ADC Raw (avg): ");
  Serial.println(adcAvg, 1);
  Serial.print("Voltage (V):   ");
  Serial.println(voltage, 4);
  Serial.print("Ipd (µA):      ");
  Serial.println(Ipd_uA, 2);
  Serial.print("P_optical (mW): ");
  Serial.println(P_mW, 4);
  Serial.print("P_optical (dBm): ");
  Serial.println(P_dBm, 2);

  // Update every 500ms
  delay(500);
}
```

---

## 7. I2C Address Scanner (Troubleshooting)

If the LCD doesn't display anything, upload this sketch first to find the correct I2C address:

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);
  Serial.println("I2C Scanner - Scanning...");

  for (byte addr = 1; addr < 127; addr++) {
    Wire.beginTransmission(addr);
    if (Wire.endTransmission() == 0) {
      Serial.print("Device found at 0x");
      Serial.println(addr, HEX);
    }
  }
  Serial.println("Scan complete.");
}

void loop() {}
```

If the address is **0x3F** instead of 0x27, change this line in the main code:
```cpp
LiquidCrystal_I2C lcd(0x3F, 16, 2);  // Change address here
```

---

## 8. Testing & Calibration Procedure

### Step 8.1 — Power-Up Test (No Laser)

1. Upload the code to ESP32.
2. Open **Serial Monitor** at **115200 baud**.
3. With **no light on the photodiode**, you should see:
   - Voltage ≈ 0 V (small offset is normal, ~10–50 mV from LM358P offset)
   - Power ≈ 0 mW
   - dBm ≈ `---` (below threshold)
4. LCD should show the splash screen, then display `--- dBm`.

### Step 8.2 — Laser Test

1. Turn on the laser module (power it from 5V rail).
2. **Aim the laser directly at the photodiode's active area** (the dark window).
3. You should see the voltage rise on the Serial Monitor.
4. Expected values for 0.25 mW incident power:
   - **V_out ≈ 2.7 V**
   - **I_pd ≈ 150 µA**
   - **P_optical ≈ 0.25 mW**
   - **P_dBm ≈ −6.02 dBm**

### Step 8.3 — Verify Calculations

| Measured | Formula | Expected |
|---|---|---|
| V_out | Read from ADC | ~2.7 V |
| I_pd | V_out / R_f = 2.7 / 18000 | ~150 µA |
| P_optical | I_pd / ℜ = 150µA / 0.6 | ~0.25 mW |
| P_dBm | 10 × log10(0.25) | **−6.02 dBm** |

### Step 8.4 — Variable Distance Test

Move the laser closer and farther from the photodiode to see the power readings change in real-time. As distance increases, the optical power decreases and the dBm value becomes more negative.

---

## 9. Common Issues & Fixes

| Problem | Likely Cause | Fix |
|---|---|---|
| LCD blank (backlight on) | Wrong I2C address | Run the I2C scanner sketch |
| LCD completely dark | No power or bad wiring | Check VCC/GND connections, adjust the blue potentiometer on the I2C backpack for contrast |
| ADC reads ~0 always | Photodiode reversed | Swap anode/cathode |
| ADC reads max (4095) | Op-amp saturated | Check if VCC is connected to pin 8, check R_f value |
| Voltage offset when no light | LM358P input offset | Normal (5–20 mV). Software can subtract this as a baseline |
| Noisy readings | EMI or loose wires | Use shorter wires, add a 100nF bypass cap between LM358P pin 8 and pin 4 |
| Readings too low | Laser not aligned | Carefully align laser beam to photodiode active area |

> [!TIP]
> **Bypass Capacitor**: For stable operation, place a **100 nF (0.1 µF) ceramic capacitor** between **LM358P Pin 8 (VCC)** and **Pin 4 (GND)**, as close to the chip as possible. This filters power supply noise and is standard practice.

---

## 10. Circuit Flow Summary

```
┌─────────┐    light    ┌────────────┐   current   ┌──────────────────┐
│  LASER  │ ──────────► │ PHOTODIODE │ ──────────► │  LM358P (TIA)    │
│ MODULE  │             │  (BPW34)   │   (Ipd)     │  Rf=18KΩ, Cf=8nF │
└─────────┘             └────────────┘             └────────┬─────────┘
                                                            │ Vout
                                                            ▼
                                                   ┌──────────────┐
                                                   │  ESP32 ADC   │
                                                   │  (GPIO 34)   │
                                                   └──────┬───────┘
                                                          │ Calculate:
                                                          │ Ipd = Vout/Rf
                                                          │ P = Ipd/ℜ
                                                          │ dBm = 10×log(P)
                                                          ▼
                                                   ┌──────────────┐
                                                   │  I2C LCD     │
                                                   │  (16×2)      │
                                                   │  Shows dBm   │
                                                   └──────────────┘
```
