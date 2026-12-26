# STM32 Peripheral Explorer — Lab Manual (Condensed Draft)

A structured, hands-on lab manual draft focused purely on **STM32 peripherals** (targeting **STM32F446** + **STM32CubeIDE / HAL**).

Each module is organized into **short, numbered experiments** that start from the simplest possible hardware interaction (e.g., turn 1 LED on) and step up cleanly to real peripheral mastery. Additional kits/modules (e.g., RTOS, DMA, Motor Control) can be added as separate tracks using the same format.

> **Status:** Condensed working draft (`v0.2`). Logical pin labels (`LED0`–`LED7`, `SW1`, `PROX_IN`, etc.) are used until the kit schematic pinout is frozen.

---

## Structured Experiment Index

| Module | Peripheral | Experiments Included |
| :-: | :--- | :--- |
| **00** | [Getting Started](labs/00-getting-started.md) | STM32CubeIDE setup, `.ioc` code gen, ST-Link flashing, Live Expressions & CoolTerm/PuTTY serial terminal |
| **01** | [GPIO](labs/01-gpio.md) | **1.1** LED ON & Blink · **1.2** 8-LED Patterns · **1.3** Switch Hold → LED ON · **1.4** Switch Toggle + Debouncing (Polling → EXTI) · **1.5** Proximity Sensor Input & Object Counter |
| **02** | [Timers & PWM](labs/02-timers-pwm.md) | **2.1** Hardware Timer Blink (No `HAL_Delay`) · **2.2** LED Brightness Control (PWM) · **2.3** DC Motor Speed & Direction (PWM + H-Bridge) · **2.4** Servo Angle Control (50 Hz PWM) |
| **03** | [ADC](labs/03-adc.md) | **3.1** Potentiometer Read & Voltage Scaling · **3.2** Analog Sensor Threshold & Hysteresis (LDR / LM35) · **3.3** Analog-to-PWM Control · **3.4** Multi-Channel ADC Read |
| **04** | [UART](labs/04-uart.md) | **4.1** PC Send & Receive via FTDI · **4.2** Interrupt Command Control (`ReceiveToIdle_IT`) · **4.3** UART IMU / Board-to-Board Link · **4.4** *(Bonus)* UART RX with DMA |
| **05** | [I²C & SPI *(Optional)*](labs/05-i2c-spi.md) | **5.1** I²C Bus Scanner · **5.2** Read an I²C Sensor (Temp / IMU) · **5.3** SPI Chip ID Read · **5.4** SPI Non-Volatile Memory Write, Reset & Verify |
| **06** | [CAN Bus](labs/06-can.md) | **6.1** Single-Board CAN Loopback Test · **6.2** Bench-to-Bench Switch/LED Control · **6.3** Bench-to-Bench Sensor-to-Actuator · **6.4** Multi-Node CAN with Hardware ID Filters |
| **07** | [LCD / Display *(Optional)*](labs/07-lcd-integration.md) | **7.1** Static Text & Live Counter · **7.2** Live Sensor Readout · **7.3** Multi-Peripheral Mini-Dashboard |

---

## Format of Each Experiment

Every experiment follows the same condensed structure:

1. **Aim** — One clear outcome.
2. **CubeIDE Setup** — Only the new `.ioc` settings needed for that step.
3. **Core Code** — Minimal STM32 HAL snippet.
4. **Expected Output** — What to verify on the board, DSO, Live Expressions, or serial terminal.
5. **Task / Variation** — One short hands-on modification for the student to implement.

---

## Repository Layout

```text
EduKitGuide/
├── README.md                  # Structured experiment index
└── labs/
    ├── 00-getting-started.md  # CubeIDE, ST-Link debugging, FTDI/Serial Terminal
    ├── 01-gpio.md             # Expt 1.1 – 1.5 (LEDs, Switch Hold/Toggle/Bounce, Proximity)
    ├── 02-timers-pwm.md       # Expt 2.1 – 2.4 (Timer IT, LED PWM, DC Motor, Servo)
    ├── 03-adc.md              # Expt 3.1 – 3.4 (Raw ADC, Thresholds, ADC→PWM, Multi-Ch)
    ├── 04-uart.md             # Expt 4.1 – 4.4 (FTDI PC TX/RX, Commands, IMU/Peer, DMA)
    ├── 05-i2c-spi.md          # Expt 5.1 – 5.4 (I2C Scan/Sensor, SPI ID/Memory)
    ├── 06-can.md              # Expt 6.1 – 6.4 (Loopback, Peer LED, Peer Sensor, Filters)
    └── 07-lcd-integration.md  # Expt 7.1 – 7.3 (Text/Counter, Sensor Readout, Dashboard)
```
