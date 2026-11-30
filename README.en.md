[Indonesia](README.md) | **English**

# Digital Measuring Tape (Meteran Digital)

A portable **ESP32**-based digital measuring tape that measures distance in real time using an **HC-SR04** ultrasonic sensor, shows the result on an **OLED** display, and includes a **laser pointer** as a visual aid. It runs on a **3.7V Li-Po** battery, making it easy to carry in the field.

Final project for the Embedded System course (CCE62307), Computer Engineering Class B, Faculty of Computer Science, Universitas Brawijaya, 2025 (Group 8).

**Videos:** [Project presentation](https://youtu.be/o_23ie8ZhjI) | [Project demonstration](https://youtu.be/0pUGtbf6jKE)

## Authors

| Profile | Name | NIM | Contribution |
| :---: | :---: | :---: | :--- |
| <a href="https://github.com/FechL"><img src="https://github.com/FechL.png" width="60" style="border-radius: 50%;" alt="FechL" /></a> | Fawwas Aliy | 235150300111009 | Coordinator, system designer, programmer, document designer, slide designer, schematic designer |
| <a href="https://github.com/rafli5131"><img src="https://github.com/rafli5131.png" width="60" style="border-radius: 50%;" alt="rafli5131" /></a> | Rafliansyah Rizqi Pratama Bukhori | 235150300111024 | Electrical assembly, procurement, programmer, system designer, block diagram designer |
|  | Evika Fatika Sari | 235150307111018 | Document designer, slide designer |
| <a href="https://github.com/TheLittleNEET"><img src="https://github.com/TheLittleNEET.png" width="60" style="border-radius: 50%;" alt="TheLittleNEET" /></a> | Irham Dzaki Alfaruq | 235150307111025 | Document designer |

## Background

In modern measurement systems, a microcontroller at the core of an embedded system enables real-time sensor data acquisition, local data processing, and digital communication with other devices. This matters for a digital measuring tape, which must be accurate, responsive, and easy to integrate into a centralized monitoring system.

Many conventional tape measures still rely on manual reading, which is prone to misinterpretation and inefficient for periodic recording. A system that automates reading and recording is therefore needed, one that is also open to extensions such as digital display, data storage, and sending data to a server over serial or wireless communication.

## Objectives

To design and build an embedded-system-based digital measuring tape that measures object distance in real time with an ultrasonic sensor and shows the result directly on a display. More specifically:

- Implement the HC-SR04 ultrasonic sensor for distance measurement at an acceptable accuracy.
- Process the measurement data on the ESP32 and convert it to centimeters.
- Show measurement results digitally on an OLED display (I2C).
- Add a laser pointer to mark the measured point, controlled manually.
- Use a battery as the main power source with stable, monitorable voltage conversion.
- Arrange all components modularly and neatly on a perfboard so the system is portable and durable.

## Features

- Real-time distance measurement in cm (one decimal place).
- Distance and battery percentage shown on an SSD1306 OLED.
- Battery voltage monitoring via the ESP32's 12-bit ADC.
- Out-of-range handling (displays "Out of range").
- FreeRTOS multitasking: distance measurement, battery monitoring, and display run as separate tasks.
- Simple software watchdog (WDT).
- Laser pointer as a visual aid, switched on manually.
- Rechargeable Li-Po battery through the microUSB port on the charger & booster module.
- 3D-designed enclosure, with components assembled on a perfboard.

## Components

| Component | Purpose | Connections |
| --- | --- | --- |
| DOIT ESP32 DevKit V1 | Main microcontroller, system logic | Sends a signal to Trig, reads Echo, computes distance, sends data to the OLED (I2C), reads the voltage sensor |
| HC-SR04 ultrasonic sensor | Measures object distance using ultrasonic waves | Trig receives a signal from the ESP32, Echo sends the echo time to the ESP32 |
| SSD1306 OLED (I2C) | Shows distance and battery percentage | Receives data from the ESP32 over SDA & SCL |
| Laser pointer | Visual pointer to the measured object | Turned on through the laser switch |
| Toggle switch | Main power switch and laser control | Connects power to the ESP32 and is wired to a digital pin as input |
| 3.7V Li-Po battery | Main power source | Connected to the charger & booster input |
| Charger & booster module | Charges the battery and boosts 3.7V to 5V | 5V output to the ESP32, HC-SR04, OLED, and laser; can be charged from a 5V adapter |
| Voltage sensor | Measures battery voltage to compute remaining percentage | Connected to an ESP32 analog pin |
| Perfboard | Mounting and soldering the components | All components are mounted and wired on it |

## Block Diagram

```mermaid
flowchart LR
    BAT[3.7V Battery] --> CHG[Charger & Booster 5V]
    CHG --> SW1[Switch]
    SW1 --> MCU[ESP32]
    BAT --> VS[Voltage Sensor]
    VS <--> MCU
    MCU <--> US[HC-SR04]
    MCU --> OLED[OLED]
    MCU --> SW2[Laser Switch]
    SW2 --> LASER[Laser Pointer]
```

The charger & booster module raises the battery voltage to a stable 5V and also charges the battery when connected to a 5V adapter. The voltage sensor measures battery voltage before boosting so the actual capacity can be determined.

## System Flow

The system flow according to the state diagram in the report:

```mermaid
flowchart TD
    OFF[System off] -->|Switch ON and battery present| INIT[Init: Serial, OLED, WDT]
    INIT --> S1[State 1: send TRIG, read ECHO, compute distance]
    S1 <--> S2[State 2: read voltage, compute battery percentage]
    S2 <--> S3[State 3: update OLED, reset WDT timer]
    WDT[WDT timeout] -->|System reset| INIT
    S1 -->|Switch OFF| OFF
```

The laser pointer and battery charging run separately from the main flow: the laser turns on or off with the laser switch, and the battery is either *charging* or *not charging* depending on whether the charger is plugged in.

## Schematic and 3D Design

The schematic was made in Fritzing. Since Fritzing has no ESP32 part, an **Arduino Nano is used as a stand-in** in the schematic image. The 3D design is the device enclosure, with openings for the HC-SR04 sensor, the OLED display, and the switch.

### Pin Mapping

| Device | Pin in `code.ino` | Pin in the report's schematic |
| --- | --- | --- |
| HC-SR04 Trig | GPIO26 | GPIO5 |
| HC-SR04 Echo | GPIO33 | GPIO18 |
| Voltage sensor (analog) | GPIO34 | GPIO36 |
| OLED SDA | GPIO21 (default I2C) | GPIO21 |
| OLED SCL | GPIO22 (default I2C) | GPIO22 |
| Laser pointer | not used in code | GPIO23 |
| Push button | not used in code | GPIO19 |
| Indicator LED | not used in code | GPIO4 |
| Charger (UART) | not used in code | TX GPIO17, RX GPIO16 |

> The OLED I2C address used is `0x3C`. The Trig, Echo, and voltage sensor pins in the code differ from the report's schematic table. Make sure your physical wiring matches the version of the code you upload.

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

The × 2 factor assumes the voltage sensor is a 1:2 voltage divider. The percentage is clamped to 0–100%.

**Watchdog (WDT)**

If the distance does not change by more than 0.1 cm for **20 seconds**, the display shows "Sistem Tidak Responsif / Mematikan..." and the program halts (`while (1)`). Reset or power-cycle the device to restart it.

> Note: since the watchdog only looks at distance changes, measuring a stationary object for more than 20 seconds will also halt the system. This limit (`WDT_TIMEOUT`) can be changed in the code.

## Installation

1. Install the **Arduino IDE** and add ESP32 board support.
2. Install these libraries via the Library Manager:
   - `Adafruit GFX Library`
   - `Adafruit SSD1306`
3. Wire the components according to the pin mapping.
4. Open `code.ino`, select the **DOIT ESP32 DEVKIT V1** board and the correct port, then click **Upload**.
5. The serial monitor uses a baud rate of **115200**.

## Usage

1. **Fully charge the battery.** Connect the microUSB port on the charger & booster module to a 5V adapter. The indicator is usually red or orange while charging and green when full.
2. **Power on** by flipping the main toggle switch to ON.
3. **Point the HC-SR04 at the target.** Face the sensor directly at a reasonably reflective surface. The optimal measuring range is 2 cm to 400 cm. Results appear in real time on the display, for example `Jarak: 125.3 cm`.
4. **Turn on the laser pointer** (optional) with the laser switch to mark the measured point.
5. **Power off** by flipping the main toggle switch to OFF. This cuts power from the charger & booster module to all components.
6. Store the device in a safe, cool, and dry place.

## Project Results

- Presentation video: https://youtu.be/o_23ie8ZhjI
- Demonstration video: https://youtu.be/0pUGtbf6jKE

## Repository Structure

```
.
├── code.ino                          # Main ESP32 program (FreeRTOS)
├── EMBED_Kelompok_8_Meteran_Digital.pdf  # Final project report
├── README.md                         # Documentation (Indonesian)
└── README.en.md                      # Documentation (English)
```

## Future Ideas

- **Portable measuring tool for builders or architects:** easy to carry, with a digital readout for fieldwork.
- **Navigation aid for people with disabilities:** the ultrasonic sensor detects obstacles ahead and gives feedback through sound or vibration, for example for visually impaired users.
- **Simple AI for motion pattern detection:** the distance data could be used to recognize object motion patterns with lightweight AI such as TinyML.

## Notes

- Ultrasonic sensors are affected by temperature, target surface, and reflection angle, so accuracy should be tested and calibrated.
- The battery percentage comes from a linear mapping of 3.30–4.20 V and is only an estimate.
- **Laser pointer:** the report says the laser is controlled by the ESP32 based on the switch state, but `code.ino` contains no laser logic. If you want the ESP32 to control the laser, the code needs to be added (the report uses GPIO23).
- **OLED size:** the report mentions a 0.91-inch OLED, while the code is configured for 128x64 (`SCREEN_HEIGHT 64`). 0.91-inch modules are usually 128x32, so adjust `SCREEN_HEIGHT` to match the module you use.
- **Diagram vs. code differences:** the state diagram mentions adding the enclosure length (B) to the distance calculation and a *system reset* on WDT timeout. The current code does not add an offset B, and on WDT timeout the program halts rather than resets.

## References

- R. Santos, *ESP32 with HC-SR04 Ultrasonic Sensor with Arduino IDE*, Random Nerd Tutorials. https://randomnerdtutorials.com/esp32-hc-sr04-ultrasonic-arduino
- R. Santos, *ESP32 OLED Display with SSD1306 0.96 inch*, Random Nerd Tutorials. https://randomnerdtutorials.com/esp32-ssd1306-oled-display-arduino-ide
- Electronics Stack Exchange, *ESP32 WROOM32E module measuring its supply voltage*. https://electronics.stackexchange.com/questions/641188
- LVGL Forum, *ESP32 OLED SSD1306 LVGL Monochrome Embedded UI Design*. https://forum.lvgl.io/t/esp32-oled-ssd1306-lvgl-monochrome-embedded-ui-design/14879
- Z. Oluwole, *Build a Real-Time Web-based Distance Monitoring System with Rust on ESP32*, Medium, 2024.
