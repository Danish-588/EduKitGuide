# Module 07 — LCD / Display & Mini-Integration *(Optional)*

**Hardware:** Either a **16×2 HD44780 LCD** (4-bit mode: `RS`, `EN`, `D4`–`D7` + contrast pot) **or** an **I²C SSD1306 OLED** (`0x3C` on `I2C1`), using a provided lightweight driver (`display.h` / `display.c`).

```c
/* Expected lightweight driver API provided in the starter project */
void Display_Init(void);
void Display_Clear(void);
void Display_SetCursor(uint8_t row, uint8_t col);
void Display_Print(const char *str);
```

---

## Expt 7.1 — Hello World & Flicker-Free Live Counter

- **Aim:** Initialize the display, position text on both rows, and update a live counter smoothly without clearing the whole screen on every loop.
- **Core Code:**
  ```c
  char     buf[17];
  uint32_t count = 0;

  Display_Init();
  Display_Clear();
  Display_SetCursor(0, 0);
  Display_Print("STM32 Lab Kit   ");

  /* Inside while (1) */
  snprintf(buf, sizeof(buf), "Count: %-9lu", count++);
  Display_SetCursor(1, 0);
  Display_Print(buf);
  HAL_Delay(250);
  ```
- **Expected Output:** Top line stays rock-steady (`STM32 Lab Kit`); bottom line counts cleanly with zero flicker or leftover trailing digits.
- **Task:** Hook up `SW1` (EXTI, Module 01) to reset `count = 0` and print `"RESET!"` briefly on Row 0.

---

## Expt 7.2 — Live Sensor Readout Display

- **Aim:** Display real-time ADC voltage / temperature (Module 03) and proximity count (Module 01) on the standalone display with no PC attached.
- **Core Code:**
  ```c
  char line0[17], line1[17];

  /* Inside while (1) — refresh at ~5 Hz */
  snprintf(line0, sizeof(line0), "V:%.2fV  T:%.1fC ", adc_volts, temp_c);
  snprintf(line1, sizeof(line1), "PROX:%3u PWM:%3u%%", obj_count, pwm_duty);

  Display_SetCursor(0, 0); Display_Print(line0);
  Display_SetCursor(1, 0); Display_Print(line1);
  HAL_Delay(200);
  ```
- **Expected Output:** Rotating `POT`, warming `LM35`, or triggering `PROX_IN` updates the screen smoothly in real time.
- **Task:** Add a simple text bar graph on Row 1 (`[########        ]`) proportional to the ADC value.

---

## Expt 7.3 — Multi-Peripheral Mini-Dashboard (Capstone)

- **Aim:** Combine at least **3 modules** from Labs 01–06 into one self-contained system with live display feedback.
- **Pick One Mini-Project:**
  1. **Smart Gate / Conveyor:** `PROX_IN` detects object → opens `SG90` Servo (`0° → 90°`) or pauses DC Motor → logs count on LCD & UART.
  2. **CAN Bus Monitor Node:** Displays the latest received `CAN` frame ID and remote bench sensor data (`CAN RX 0x1A3 OK / ADC0 2.41V 73%`).
  3. **UART / IMU Tilt Controller:** Reads tilt from a UART/I²C IMU → drives `SG90` Servo to match → shows live angle on the display.

---

## Quick Checks

- **Common Pitfalls:** Blank/solid-blocks 16×2 LCD = adjust the **contrast pot** first · Calling `Display_Clear()` inside a fast loop causes flicker (overwrite fixed-width padded strings instead) · Never call slow LCD/I²C display writes inside an EXTI/UART/CAN ISR — update a volatile variable in the ISR and redraw in `while (1)`.
- **Viva:** Why does 4-bit LCD mode save 4 GPIO pins? · Why is 5–10 Hz an ideal refresh rate for human-readable displays?
