[Indonesia](README.md) | **English**

# Digital Measuring Tape (Meteran Digital)

A portable **ESP32**-based digital measuring tape that measures distance in real time using an **HC-SR04** ultrasonic sensor, shows the result on an **OLED** display, and includes a **laser pointer** as a visual aid. It runs on a **3.7V Li-Po** battery, making it easy to carry in the field.

Final project for the Embedded System course, Computer Engineering Class B, Faculty of Computer Science, Universitas Brawijaya, 2025 (Group 8).

## Authors

| Profile | Name | NIM |
| :---: | :---: | :---: |
| <a href="https://github.com/FechL"><img src="https://github.com/FechL.png" width="60" style="border-radius: 50%;" alt="FechL" /></a> | Fawwas Aliy | 235150300111009 |
| <a href="https://github.com/rafli5131"><img src="https://github.com/rafli5131.png" width="60" style="border-radius: 50%;" alt="rafli5131" /></a> | Rafliansyah Rizqi Pratama Bukhori | 235150300111024 |
|  | Evika Fatika Sari | 235150307111018 |
| <a href="https://github.com/TheLittleNEET"><img src="https://github.com/TheLittleNEET.png" width="60" style="border-radius: 50%;" alt="TheLittleNEET" /></a> | Irham Dzaki Alfaruq | 235150307111025 |

## Background

Conventional manual tape measures tend to be less accurate and impractical. Microcontrollers enable real-time measurement, data processing, and efficient digital communication, so an automatic, accurate digital measuring tape that integrates easily with monitoring systems is needed.

## Objectives

- Measure distance with an HC-SR04 ultrasonic sensor at an acceptable accuracy.
- Process and convert the data on the microcontroller into centimeters.
- Show measurement results digitally on an OLED display.
- Add a laser pointer for pointing at objects, controlled manually.
- Use a battery as the power source with stable voltage conversion.

## Features

- Real-time distance measurement in cm (one decimal place).
- Distance and battery percentage shown on a 128x64 SSD1306 OLED.
- Battery voltage monitoring via the ESP32's 12-bit ADC.
- Out-of-range handling (displays "Out of range").
- FreeRTOS multitasking: distance measurement, battery monitoring, and display run as separate tasks.
- Simple software watchdog (WDT).
- Laser pointer switched on/off manually.
- Rechargeable Li-Po battery via a charger & booster module.

## Components

| Component | Purpose |
| --- | --- |
| ESP32 | Main microcontroller |
| HC-SR04 ultrasonic sensor | Distance measurement |
| SSD1306 128x64 OLED (I2C) | Shows distance and battery level |
| Laser pointer | Points at the measured object |
| 3.7V Li-Po battery | Power source |
| Charger & booster module | Charges the battery and boosts 3.7V to 5V |
| Voltage sensor | Reads battery voltage |
| Toggle switch | Powers the system and controls the laser |
| Perfboard | Mounting and soldering the components |

## Block Diagram

```mermaid
flowchart LR
    BAT[3.7V Battery] <--> CHG[Charger & Booster 5V]
    CHG --> SW1[Switch]
    SW1 --> MCU[ESP32]
    BAT --> VS[Voltage Sensor]
    VS <--> MCU
    MCU <--> US[HC-SR04]
    MCU --> OLED[OLED]
    CHG --> SW2[Laser Switch]
    SW2 --> LASER[Laser Pointer]
```

## Pin Mapping (per `code.ino`)

| Device | ESP32 Pin |
| --- | --- |
| HC-SR04 Trig | GPIO26 |
| HC-SR04 Echo | GPIO33 |
| Voltage sensor (analog) | GPIO34 |
| OLED SDA | GPIO21 (default I2C) |
| OLED SCL | GPIO22 (default I2C) |

> The OLED I2C address used is `0x3C`. The pins above follow the source code. The pin table in the presentation slides (e.g. Trig GPIO5, Echo GPIO18, voltage sensor GPIO36) differs from the code, so make sure your physical wiring matches the version you upload.

## How It Works

The program runs on FreeRTOS with three tasks:

| Task | Core | Period | Purpose |
| --- | --- | --- | --- |
| `ultrasonicTask` | 1 | 500 ms | Sends a 10 µs trigger pulse, reads the echo (`pulseIn`, 30 ms timeout), and computes distance. |
| `batteryTask` | 1 | 1000 ms | Reads battery voltage and converts it to a percentage. |
| `displayAndWDTTask` | 0 | 500 ms | Updates the OLED and runs the watchdog. |

**Distance calculation**

```
distance (cm) = echo duration (µs) × 0.0343 / 2
```

If no echo is received within 30 ms, distance is set to `-1` and the display shows "Out of range".

**Battery calculation**

```
voltage = (ADC value / 4095) × 3.3 × 2
percent = map(voltage, 3.30 V → 4.20 V, 0 → 100 %)
```

The × 2 factor assumes the voltage sensor halves the battery voltage. The percentage is clamped to 0–100%.

**Watchdog (WDT)**

If the distance does not change by more than 0.1 cm for **20 seconds**, the display shows "Sistem Tidak Responsif / Mematikan..." and the program halts (`while (1)`). Reset or power-cycle the device to restart it.

> Note: since the watchdog only looks at distance changes, measuring a stationary object for more than 20 seconds will also halt the system. This limit (`WDT_TIMEOUT`) can be changed in the code.

## Installation

1. Install the **Arduino IDE** and add ESP32 board support.
2. Install these libraries via the Library Manager:
   - `Adafruit GFX Library`
   - `Adafruit SSD1306`
3. Wire the components according to the pin mapping.
4. Open `code.ino`, select your ESP32 board and port, then click **Upload**.
5. The serial monitor uses a baud rate of **115200**.

## Usage

1. Make sure the battery is installed and charged.
2. Flip the switch to start the system.
3. Point the HC-SR04 at the target.
4. Turn on the laser pointer to aim accurately.
5. Switch the device off when finished.
6. Recharge the battery when it runs low.

## Repository Structure

```
.
├── code.ino      # Main ESP32 program (FreeRTOS)
├── README.md     # Documentation (Indonesian)
└── README.en.md  # Documentation (English)
```

## Future Ideas

- A portable, practical distance-measuring aid for builders and architects.
- An automatic distance measurer for people with disabilities, e.g. as a navigation aid.
- Simple AI, e.g. recognizing object motion patterns from distance data.

## Notes

- Ultrasonic sensors are affected by temperature, target surface, and reflection angle, so accuracy should be tested and calibrated.
- The battery percentage comes from a linear mapping of 3.30–4.20 V and is only an estimate.
