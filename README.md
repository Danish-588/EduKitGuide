# STM32 Peripheral Explorer — Lab Manual (Condensed Draft)

A hands-on, peripheral-first lab manual built for an undergraduate **STM32 Lab Trainer** (targeting **STM32F446RE / Nucleo-F446RE** with **STM32CubeIDE & HAL**).

Each lab bundles 2–3 real devices around a single STM32 peripheral block so students spend lab time exploring how hardware behaves rather than wiring breadboards or reading boilerplate.

> **Status:** Condensed working draft (`v0.1`). Pin labels use logical names (`LED0`, `BTN1`, `PROX_IN`, etc.) until the carrier PCB rev pinout is frozen. Additional kit tracks (e.g., RTOS, DMA/DSP, Motor Control) can live alongside this core peripheral track.

---

## Syllabus Overview

| Lab | Peripheral | Bundled Hardware | Focus |
| :-: | :--- | :--- | :--- |
| **00** | [Getting Started](labs/00-getting-started.md) | Nucleo-F446RE + ST-Link | STM32CubeIDE project flow, flashing, Live Expressions & serial terminal |
| **01** | [GPIO](labs/01-gpio.md) | LEDs, Push Button, Proximity Sensor | Outputs, digital inputs, observing & fixing switch bounce, Polling vs. EXTI |
| **02** | [Timers & PWM](labs/02-timers-pwm.md) | LED, DC Motor, SG90 Servo | `PSC`/`ARR`/`CCR` math, LED dimming, DC motor speed, 50 Hz servo angles |
| **03** | [ADC](labs/03-adc.md) | Analog Sensor(s) (Pot / LDR / LM35) | 12-bit sampling, voltage & unit scaling, sensor-to-PWM/threshold loops |
| **04** | [UART](labs/04-uart.md) | PC Terminal (VCP) + UART IMU / Peer Board | Baud/framing, `printf` console, `ReceiveToIdle_IT`, parsing live sensor packets |
| **05** | [I²C & SPI *(Optional)*](labs/05-i2c-spi.md) | I²C Sensor (IMU/Temp) + SPI Memory (EEPROM/Flash) | Side-by-side synchronous buses: bus scanning & addressing vs. full-duplex `CS` |
| **06** | [CAN Bus](labs/06-can.md) | Bench-to-Bench Transceiver Link (`500 kbps`) | `bxCAN` bit timing, loopback self-test, multi-board control & ID filters |
| **07** | [Display & Integration *(Optional)*](labs/07-lcd-integration.md) | 16×2 LCD (4-bit) or I²C OLED | Using a clean display driver to build a multi-peripheral live dashboard |

---

## How Every Lab Works

Each module follows a compact, repeatable lab rhythm:

1. **STM32CubeIDE Setup** — Exact `.ioc` peripheral parameters (no guessing).
2. **Minimal Reference Code** — Short, clean HAL code to get hardware responding in minutes.
3. **See It → Try It → Change It**
   - **See It:** Flash and observe the hardware working immediately.
   - **Try It:** Inspect variables, waveforms, or bus output in the debugger/terminal.
   - **Change It:** 2–3 targeted modifications that combine peripherals or push edge cases.
4. **Pitfalls & Viva Checks** — The exact STM32 gotchas students hit + 3–4 quick conceptual questions.

---

## Repository Layout

```text
EduKitGuide/
├── README.md                  # Syllabus overview & lab index
└── labs/
    ├── 00-getting-started.md  # CubeIDE, ST-Link debugging, Serial Terminal
    ├── 01-gpio.md             # LED, Push Button (debounce/EXTI), Proximity Sensor
    ├── 02-timers-pwm.md       # Timers, LED dimming, DC motor speed, Servo angle
    ├── 03-adc.md              # 12-bit ADC & analog sensors
    ├── 04-uart.md             # PC serial & UART IMU / board-to-board
    ├── 05-i2c-spi.md          # Optional: I2C sensor & SPI memory
    ├── 06-can.md              # Bench-to-bench CAN bus & filters
    └── 07-lcd-integration.md  # Optional: LCD/OLED dashboard mini-project
```
