# Module 02 — Timers & PWM (Timer Interrupt, LED Dimming, DC Motor & Servo)

**Hardware:** PWM-capable LED (`TIM3_CH1`), Brushed DC Motor + H-Bridge driver (`TIM3_CH2` + `DIR` GPIO), SG90 Servo (`TIM2_CH1`, 5 V supply).

**Core Formula** (assuming $f_{\text{TIM}} = 84\text{ MHz}$):

$$f_{\text{PWM}} = \frac{f_{\text{TIM}}}{(\text{PSC} + 1) \times (\text{ARR} + 1)}, \qquad \text{Duty (\%)} = \frac{\text{CCR}}{\text{ARR} + 1} \times 100$$

---

## Expt 2.1 — Hardware Timer Blink (No `HAL_Delay`)

- **Aim:** Generate an exact 1 Hz periodic interrupt using an STM32 hardware timer instead of blocking the CPU with `HAL_Delay()`.
- **CubeIDE Setup:**
  1. Open **Timers → TIM4**, `Clock Source` = `Internal Clock`.
  2. Set `Prescaler (PSC)` = `8399` (10 kHz tick), `Counter Period (ARR)` = `4999` (500 ms overflow → 1 Hz toggle).
  3. In **NVIC Settings**, enable `TIM4 global interrupt`.
- **Core Code:**
  ```c
  /* Before while (1) */
  HAL_TIM_Base_Start_IT(&htim4);

  /* Callback — fires every 500 ms automatically */
  void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {
      if (htim == &htim4) {
          HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
      }
  }
  ```
- **Expected Output:** `LED0` blinks at exactly 1 Hz while `while (1)` remains completely empty and free.
- **Task:** Change `ARR` to blink at 5 Hz, and verify `LED0` keeps blinking smoothly even while you poll `SW1` in `while (1)`.

---

## Expt 2.2 — LED Brightness Control Using PWM

- **Aim:** Generate a 10 kHz PWM signal on a timer channel and vary its duty cycle from 0% to 100% to smoothly fade an LED.
- **CubeIDE Setup:**
  1. **Timers → TIM3**, `Clock Source` = `Internal Clock`, `Channel 1` = `PWM Generation CH1` (connected to LED).
  2. `PSC = 83` (1 MHz / 1 µs tick), `ARR = 99` (`10 kHz` PWM, so `CCR1 = 0..100` equals `0%..100%` duty).
- **Core Code:**
  ```c
  HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1);

  /* Inside while (1): breathing LED */
  for (uint32_t duty = 0; duty <= 100; duty++) {
      __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, duty);
      HAL_Delay(15);
  }
  for (int32_t duty = 100; duty >= 0; duty--) {
      __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, (uint32_t)duty);
      HAL_Delay(15);
  }
  ```
- **Expected Output:** LED smoothly brightens and dims; on a DSO, the waveform shows a fixed `100 µs` period with changing pulse width.
- **Task:** Use `SW1` and `SW2` to step brightness up/down by 20% per press (clamped `0..100`).

---

## Expt 2.3 — DC Motor Speed & Direction Control

- **Aim:** Vary brushed DC motor speed via 10 kHz PWM and reverse rotation direction using an H-bridge driver.
- **CubeIDE Setup:**
  1. On **TIM3**, enable `Channel 2` = `PWM Generation CH2` (same 10 kHz settings as Expt 2.2) connected to motor driver `EN`/`IN1`.
  2. Configure `MOTOR_DIR` (`IN2`) as `GPIO_Output` (initial `LOW`).
- **Core Code:**
  ```c
  HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_2);

  /* Ramp speed from 50% -> 100% in 10% steps */
  HAL_GPIO_WritePin(MOTOR_DIR_GPIO_Port, MOTOR_DIR_Pin, GPIO_PIN_RESET); // Forward
  for (uint32_t duty = 50; duty <= 100; duty += 10) {
      __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_2, duty);
      HAL_Delay(1500);
  }
  __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_2, 0); // Stop
  HAL_Delay(1000);
  ```
- **Expected Output:** Motor steps up cleanly in speed; note the minimum duty cycle (~30–45%) required to overcome static friction (deadband).
- **Task:** Add direction reversal: stop for 500 ms (never snap straight from 100% forward to 100% reverse!), flip H-bridge direction pins, and ramp up in reverse.

---

## Expt 2.4 — Servo Motor (`SG90`) Angle Control (50 Hz PWM)

- **Aim:** Configure a separate 50 Hz (20 ms period) timer to position a standard SG90 servo to exact angles (`0°`–`180°`).
- **CubeIDE Setup:**
  1. **Timers → TIM2** (separate from `TIM3` because servo requires 50 Hz!), `Clock Source` = `Internal Clock`, `Channel 1` = `PWM Generation CH1`.
  2. `PSC = 83` (1 µs tick), `ARR = 19999` (`20,000 µs = 20 ms = 50 Hz`).
- **Core Code:**
  ```c
  static void Servo_SetAngle(uint8_t deg) {
      if (deg > 180) deg = 180;
      uint32_t pulse_us = 1000 + ((uint32_t)deg * 1000) / 180; // 1.0 ms..2.0 ms
      __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, pulse_us);
  }

  HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);

  /* Inside while (1): snap to 0, 90, 180 degrees */
  Servo_SetAngle(0);   HAL_Delay(1000);
  Servo_SetAngle(90);  HAL_Delay(1000);
  Servo_SetAngle(180); HAL_Delay(1000);
  ```
- **Expected Output:** Servo arm moves cleanly to `0°`, `90°`, and `180°`; DSO shows a `20 ms` period with pulse widths of `1.0 ms`, `1.5 ms`, and `2.0 ms`.
- **Task:** Calibrate your specific SG90's end stops (many SG90s use `500–2400 µs` for full 180°), then trigger a `0° → 90°` gate open whenever the Lab 01 proximity sensor detects an object.

---

## Key HAL APIs & Quick Checks

| API / Macro | Purpose |
| :--- | :--- |
| `HAL_TIM_Base_Start_IT(&htim)` | Start periodic timer update interrupt |
| `HAL_TIM_PWM_Start(&htim, ch)` | Enable PWM waveform on timer channel |
| `__HAL_TIM_SET_COMPARE(&htim, ch, val)` | Update `CCRx` (duty / pulse width) on the fly |

- **Common Pitfalls:** Forgetting `HAL_TIM_PWM_Start()` · Putting 10 kHz DC motor and 50 Hz servo on channels of the *same* timer (all channels share one `ARR`) · Powering servo/motor off `3.3 V` instead of `5 V`.
- **Viva:** Why does a servo need a 50 Hz PWM signal while a DC motor uses ~10 kHz? · How does `ARR` affect PWM duty resolution?
