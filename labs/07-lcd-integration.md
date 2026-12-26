# Lab 07 — Display (LCD / OLED) & Mini-Integration *(Optional)*

**Goal:** Give your embedded system a standalone user interface—using a lightweight display driver to combine peripherals from Labs 01–06 into a live status dashboard without a PC attached.

---

## Hardware Block

Use whichever display is populated on your kit:

- **Option A — 16×2 Character LCD (`HD44780`, 4-bit mode):** 6 GPIOs (`RS`, `EN`, `D4`–`D7`) + contrast trimpot
- **Option B — 0.96" I²C OLED (`SSD1306`, `128×64`):** Plugs directly into `I2C1` (address `0x3C`)

> **Pedagogy Note:** Provide a small pre-tested driver (`lcd.c`/`lcd.h` or `ssd1306.c`/`ssd1306.h`) in the starter project. Students should understand the bus underneath (GPIO timing or I²C) without spending two hours debugging HD44780 power-on delays.

---

## Minimal Driver API (Keep It Simple)

```c
void Display_Init(void);
void Display_Clear(void);
void Display_SetCursor(uint8_t row, uint8_t col);
void Display_Print(const char *str);
```

### Example: Standalone Multi-Peripheral Dashboard

```c
char line0[17];
char line1[17];

Display_Init();
Display_Clear();

/* Inside while (1) — refresh at ~5 Hz (every 200 ms) to avoid flicker */
snprintf(line0, sizeof(line0), "CAN RX 0x%03X OK ", (unsigned)last_can_id);
snprintf(line1, sizeof(line1), "ADC0 %.2fV %3u%%", adc_volts, (unsigned)pwm_duty);

Display_SetCursor(0, 0);
Display_Print(line0);
Display_SetCursor(1, 0);
Display_Print(line1);

HAL_Delay(200);
```

---

## Mini-Integration Ideas (Pick One as a Capstone)

| Mini-Project | Peripherals Combined | What It Does |
| :--- | :--- | :--- |
| **Smart Gate / Conveyor** | `GPIO` (Proximity) + `PWM` (Servo/Motor) + `LCD` | Proximity sensor detects an object, opens servo gate or stops motor, increments count on LCD |
| **Analog Telemetry Monitor** | `ADC` (LM35/LDR/Pot) + `PWM` (LED/Motor) + `UART` + `LCD` | Reads sensor, adjusts fan/motor speed proportionally, shows live values on LCD and PC terminal |
| **Remote CAN Node** | `CAN` + `GPIO` (Buttons) + `ADC` + `LCD` | Displays live incoming CAN ID and remote bench sensor data on the 16×2 screen |

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - **Blank/all-boxes 16×2 LCD:** Turn the **contrast potentiometer** (`VEE` pin) first before debugging code!
  - **Flickering screen:** Don't call `Display_Clear()` inside a fast `while (1)` loop — overwrite fixed-width padded strings (`%3u`, trailing spaces) at `(row, col)` instead.
  - **Slow LCD writes inside an ISR:** Never update an LCD or I²C OLED from inside `HAL_GPIO_EXTI_Callback()` or `HAL_CAN_RxFifo0MsgPendingCallback()` — update a volatile variable in the ISR and redraw in `while (1)`.
- **Viva Checks:**
  1. Why does 4-bit HD44780 mode save 4 MCU pins at the cost of sending each byte in two nibbles?
  2. Why does refreshing a display at 5–10 Hz in `while (1)` work better than redrawing on every single loop iteration?
