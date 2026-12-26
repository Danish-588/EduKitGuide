# Module 03 — ADC (Analog Sampling, Thresholds & Sensor-to-PWM)

**Hardware:** Analog inputs on `ADC1` (`0 V – 3.3 V` max): Potentiometer (`POT`), Light-Dependent Resistor (`LDR`), and/or `LM35` temperature sensor (`5 V` supply, `10 mV/°C` output).

> **Safety Rule:** STM32 ADC pins accept **3.3 V max**. Never apply 5 V directly to an ADC input.

---

## Expt 3.1 — Read Potentiometer & Convert to Voltage

- **Aim:** Sample an analog potentiometer using STM32's 12-bit ADC and convert raw counts (`0–4095`) into voltage (`0.00–3.30 V`).
- **CubeIDE Setup:**
  1. **Analog → ADC1:** Enable `IN0` (`PA0`).
  2. `Resolution` = `12 bits`, `Data Alignment` = `Right`, `Continuous Conversion` = `Disabled`, `Sampling Time` = `84 Cycles`.
- **Core Code:**
  ```c
  volatile uint16_t adc_raw   = 0;
  volatile float    adc_volts = 0.0f;

  static uint16_t ADC_ReadOnce(void) {
      HAL_ADC_Start(&hadc1);
      HAL_ADC_PollForConversion(&hadc1, 10);
      uint16_t val = (uint16_t)HAL_ADC_GetValue(&hadc1);
      HAL_ADC_Stop(&hadc1);
      return val;
  }

  /* Inside while (1) */
  adc_raw   = ADC_ReadOnce();
  adc_volts = (adc_raw * 3.3f) / 4095.0f;
  HAL_Delay(100);
  ```
- **Expected Output:** Rotate `POT` and watch `adc_raw` (`0..4095`) and `adc_volts` (`0.0..3.3`) update in **Live Expressions**. Cross-check `adc_volts` against a multimeter on `PA0`.
- **Task:** Average 16 consecutive readings in a loop and compare LSB jitter against a single reading.

---

## Expt 3.2 — Analog Sensor Threshold & Hysteresis (LDR / LM35)

- **Aim:** Read a real sensor (`LDR` or `LM35`) and switch an LED/relay cleanly without chattering near the threshold.
- **CubeIDE Setup:** Same `ADC1` setup as Expt 3.1 (connected to `LDR` divider or `LM35`) + `LED0` as `GPIO_Output`.
- **Core Code:**
  ```c
  /* Example for LM35 (10 mV/°C -> temp_c = volts * 100.0f) */
  volatile float temp_c = 0.0f;
  static uint8_t alarm_on = 0;

  adc_raw   = ADC_ReadOnce();
  adc_volts = (adc_raw * 3.3f) / 4095.0f;
  temp_c    = adc_volts * 100.0f;

  /* Hysteresis band: ON above 32°C, OFF below 30°C */
  if (!alarm_on && temp_c > 32.0f)      alarm_on = 1;
  else if (alarm_on && temp_c < 30.0f)  alarm_on = 0;

  HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, alarm_on ? GPIO_PIN_SET : GPIO_PIN_RESET);
  ```
- **Expected Output:** Warming `LM35` with your fingers (or covering the `LDR`) cleanly switches `LED0` ON above the upper threshold and holds it ON until the reading drops below the lower threshold.
- **Task:** Build an **8-LED bar graph** (`LED0`–`LED7`) showing live light intensity (`LDR`) or pot level from 0 to 8 lit LEDs.

---

## Expt 3.3 — Analog-to-PWM Control (Pot → LED / Motor / Servo)

- **Aim:** Connect ADC input directly to a PWM output so turning a knob smoothly controls an actuator in real time.
- **CubeIDE Setup:** Combine `ADC1` (Expt 3.1) with `TIM3_CH1` (LED/Motor, 10 kHz) and/or `TIM2_CH1` (Servo, 50 Hz) from Module 02.
- **Core Code:**
  ```c
  HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1);
  HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);

  /* Inside while (1) */
  adc_raw = ADC_ReadOnce();

  uint32_t duty     = ((uint32_t)adc_raw * 100) / 4095;         // 0..100%
  uint32_t pulse_us = 1000 + ((uint32_t)adc_raw * 1000) / 4095; // 1000..2000 us

  __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, duty);     // LED / Motor speed
  __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, pulse_us); // Servo angle
  HAL_Delay(20);
  ```
- **Expected Output:** Rotating `POT` smoothly dims the LED (or ramps motor speed) and sweeps the servo from `0°` to `180°` in sync.
- **Task:** Add a deadzone so the DC motor stays completely OFF (`duty = 0`) whenever `adc_raw < 400`.

---

## Expt 3.4 — Multi-Channel ADC Read (2 Analog Sensors)

- **Aim:** Sample two analog channels (e.g., `POT` on `IN0` and `LDR`/`LM35` on `IN1`) continuously without CPU polling using **Scan Mode + DMA**.
- **CubeIDE Setup:**
  1. Enable `IN0` and `IN1` on `ADC1`.
  2. Set `Scan Conversion Mode = Enabled`, `Continuous Conversion Mode = Enabled`, `DMA Continuous Requests = Enabled`, `Number of Conversion = 2` (Rank 1 = `IN0`, Rank 2 = `IN1`).
  3. Under **DMA Settings**, add `ADC1` (`Circular`, Half Word `16-bit`, Memory Increment = checked).
- **Core Code:**
  ```c
  volatile uint16_t adc_buf[2] = {0}; // [0]=POT, [1]=Sensor

  /* Call ONCE before while (1) — DMA keeps adc_buf[] updated forever */
  HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_buf, 2);
  ```
- **Expected Output:** Both `adc_buf[0]` and `adc_buf[1]` update continuously in **Live Expressions** while `while (1)` does zero ADC calls.
- **Task:** Use `POT` (`adc_buf[0]`) as a live adjustable threshold for the `LDR`/`LM35` sensor (`adc_buf[1]`) to toggle `LED0`.

---

## Key HAL APIs & Quick Checks

| API | Purpose |
| :--- | :--- |
| `HAL_ADC_Start` / `PollForConversion` / `GetValue` | Single-shot blocking ADC read |
| `HAL_ADC_Start_DMA(&hadc1, buf, n)` | Continuous background multi-channel sampling via DMA |

- **Common Pitfalls:** Integer math `adc_raw / 4095` evaluates to `0` (multiply by `3.3f` first) · Short sampling time (`3 Cycles`) gives noisy readings on high-impedance LDR dividers.
- **Viva:** What is 1 LSB in millivolts for a 12-bit ADC at 3.3 V? · Why does DMA scale better than polling when sampling multiple sensors?
