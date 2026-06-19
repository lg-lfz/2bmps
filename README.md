## I2C Verdrahtung – Zwei BMP280

### Arduino Uno

| BMP280 | Arduino Uno |
|--------|-------------|
| VCC (beide) | 3.3V |
| GND (beide) | GND |
| SDA (beide) | A4 |
| SCL (beide) | A5 |
| SDO Sensor 1 | GND → Adresse `0x76` |
| SDO Sensor 2 | VCC → Adresse `0x77` |

> ⚠️ Beide SDA-Leitungen zusammen an A4, beide SCL an A5 — einfach parallel verbinden.

---

### ESP32

| BMP280 | ESP32 |
|--------|-------|
| VCC (beide) | 3.3V |
| GND (beide) | GND |
| SDA (beide) | GPIO 21 |
| SCL (beide) | GPIO 22 |
| SDO Sensor 1 | GND → Adresse `0x76` |
| SDO Sensor 2 | VCC → Adresse `0x77` |

> ⚠️ ESP32 arbeitet mit **3.3V** — BMP280 ist damit direkt kompatibel, kein Levelshifter nötig.

---

### Schematisch (gilt für beide)

```
          ┌─────────────┐
          │   BMP280 #1 │
Arduino   │  SDO → GND  │
A4 ───────┤ SDA         │
A5 ───────┤ SCL         │
3.3V ─────┤ VCC         │
GND ──────┤ GND         │
          └─────────────┘
          ┌─────────────┐
          │   BMP280 #2 │
          │  SDO → VCC  │
    ──────┤ SDA         │  (parallel zu #1)
    ──────┤ SCL         │
3.3V ─────┤ VCC         │
GND ──────┤ GND         │
          └─────────────┘
```

Der Code bleibt für beide Boards identisch — beim ESP32 keine Anpassung nötig,
da die Adafruit-Bibliothek automatisch die Standard-I2C-Pins verwendet.

---

### Code

**Required library:** `Adafruit BMP280` (install via Arduino Library Manager)

```cpp
#include <Wire.h>
#include <Adafruit_BMP280.h>

Adafruit_BMP280 bmp1;  // SDO to GND → 0x76
Adafruit_BMP280 bmp2;  // SDO to VCC → 0x77

void setup() {
  Serial.begin(9600);

  if (!bmp1.begin(0x76)) {
    Serial.println("Sensor 1 not found! Check wiring.");
    while (1);
  }
  if (!bmp2.begin(0x77)) {
    Serial.println("Sensor 2 not found! Check wiring.");
    while (1);
  }

  Serial.println("Both sensors initialized.");
  Serial.println("---");
}

void loop() {
  Serial.println("=== Sensor 1 (0x76) ===");
  Serial.print("Temperature : ");
  Serial.print(bmp1.readTemperature());
  Serial.println(" C");
  Serial.print("Pressure    : ");
  Serial.print(bmp1.readPressure() / 100.0F);
  Serial.println(" hPa");
  Serial.print("Altitude    : ");
  Serial.print(bmp1.readAltitude(1013.25));
  Serial.println(" m");

  Serial.println("=== Sensor 2 (0x77) ===");
  Serial.print("Temperature : ");
  Serial.print(bmp2.readTemperature());
  Serial.println(" C");
  Serial.print("Pressure    : ");
  Serial.print(bmp2.readPressure() / 100.0F);
  Serial.println(" hPa");
  Serial.print("Altitude    : ");
  Serial.print(bmp2.readAltitude(1013.25));
  Serial.println(" m");

  Serial.println("---");
  delay(2000);
}
```

**Example Serial Monitor output:**
```
Both sensors initialized.
---
=== Sensor 1 (0x76) ===
Temperature : 23.45 C
Pressure    : 1008.72 hPa
Altitude    : 38.10 m
=== Sensor 2 (0x77) ===
Temperature : 23.61 C
Pressure    : 1008.68 hPa
Altitude    : 38.43 m
---
```
