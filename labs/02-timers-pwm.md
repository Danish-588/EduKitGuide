# Lab 02 — Timers & PWM: LED Dimming, DC Motor & Servo

**Goal:** Understand STM32 hardware timers (`PSC`, `ARR`, `CCR`) and use PWM channels to control three completely different physical loads: LED brightness, DC motor speed, and SG90 servo angle.

---

## Hardware Block

- **LED PWM:** Any timer-mapped LED pin (e.g., `TIM3_CH1`)
- **DC Motor:** Brushed DC motor driven via H-bridge / MOSFET driver (`PWM` + optional `DIR` GPIO)
- **Servo Motor:** Standard `SG90` hobby servo (`50 Hz` PWM signal, powered from `5 V` rail)

---

## Timer Math (One Formula for Everything)

$$f_{\text{PWM}} = \frac{f_{\text{TIM}}}{(\text{PSC} + 1) \times (\text{ARR} + 1)}, \qquad \text{Duty Cycle (\%)} = \frac{\text{CCR}}{\text{ARR} + 1} \times 100$$

Assuming $f_{\text{TIM}} = 84\text{ MHz}$:

| Load | Target Frequency | `PSC` | `ARR` (Period) | `CCR` Range & Meaning |
| :--- | :--- | :---: | :---: | :--- |
| **LED & DC Motor** (`TIM3`) | **10 kHz** (quiet, flicker-free) | `84 - 1` (1 µs tick) | `100 - 1` (100 µs) | `0` – `100` → directly equals **0% – 100% duty** |
| **SG90 Servo** (`TIM2`) | **50 Hz** (20 ms frame) | `84 - 1` (1 µs tick) | `20000 - 1` (20 ms) | `1000` (1.0 ms = **0°**) to `2000` (2.0 ms = **180°**) |

*(Use two separate timers because LED/DC motor wants ~10 kHz while the servo requires 50 Hz.)*

---

## STM32CubeIDE (`.ioc`) Setup

1. **TIM3 (LED + DC Motor):**
   - `Clock Source` = `Internal Clock`
   - `Channel 1` = `PWM Generation CH1` (LED), `Channel 2` = `PWM Generation CH2` (DC Motor)
   - `Prescaler (PSC)` = `83`, `Counter Period (ARR)` = `99`
2. **TIM2 (SG90 Servo):**
   - `Clock Source` = `Internal Clock`
   - `Channel 1` = `PWM Generation CH1`
   - `Prescaler (PSC)` = `83`, `Counter Period (ARR)` = `19999`
3. *(Optional)* Add a **Timer Update Interrupt** on `TIM4` (`PSC = 8399`, `ARR = 9999` → `1 Hz` tick) to see periodic hardware interrupts without `HAL_Delay()`.

---

## Key HAL APIs

| Function / Macro | Purpose |
| :--- | :--- |
| `HAL_TIM_PWM_Start(&htimx, TIM_CHANNEL_y)` | Starts PWM waveform output on the pin |
| `HAL_TIM_PWM_Stop(&htimx, TIM_CHANNEL_y)` | Stops PWM output |
| `__HAL_TIM_SET_COMPARE(&htimx, TIM_CHANNEL_y, val)` | Updates `CCRy` (duty cycle / pulse width) on the fly without stopping the timer |
| `HAL_TIM_Base_Start_IT(&htim4)` | Starts periodic timer update interrupt (`HAL_TIM_PeriodElapsedCallback`) |

---

## Minimal Reference Code

```c
/* Helper: map 0..180 deg to 1000..2000 us pulse (tune 500..2500 if SG90 range differs) */
static void Servo_SetAngle(uint8_t angle) {
    if (angle > 180) angle = 180;
    uint32_t pulse_us = 1000 + ((uint32_t)angle * 1000) / 180;
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, pulse_us);
}

/* Before while (1) */
HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1); // LED
HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_2); // DC Motor
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1); // Servo

/* Inside while (1) */
for (uint8_t duty = 0; duty <= 100; duty += 10) {
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, duty); // LED fades smoothly
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_2, duty); // DC motor ramps up
    Servo_SetAngle((duty * 180) / 100);                 // Servo sweeps 0 -> 180 deg
    HAL_Delay(400);
}
```

---

## Explore: See It → Try It → Change It

1. **See It:** Flash and watch all three loads respond to PWM simultaneously. Note the **deadband** on the DC motor (it vibrates before spinning around ~30–50% duty due to static friction).
2. **Try It (Oscilloscope Check):** Probe the LED/motor PWM pin and the servo PWM pin on a DSO. Confirm:
   - Motor PWM period = `100 µs` (10 kHz), varying width.
   - Servo PWM period = `20 ms` (50 Hz), pulse width moving between `1 ms` and `2 ms`.
3. **Change It:**
   - Use `BTN1` and `BTN2` (from Lab 01 EXTI) to step servo angle by ±30° or toggle DC motor direction.
   - Replace `HAL_Delay(400)` with a `TIM4` update interrupt (`HAL_TIM_PeriodElapsedCallback`) so LED fading runs smoothly while buttons stay instantly responsive.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - Forgetting `HAL_TIM_PWM_Start()` — CubeMX only *initializes* the timer; it does not start output.
  - Putting Servo (`50 Hz`) and DC Motor (`10 kHz`) on two channels of the *same* timer — all channels on one timer share one `PSC` and `ARR` (frequency).
  - Powering the servo/motor off the Nucleo's `3.3 V` pin instead of the `5 V` supply causes brownout resets.
- **Viva Checks:**
  1. Why do we pick ~10 kHz for a DC motor, ~500 Hz–1 kHz for an LED, and strictly 50 Hz for an SG90 servo?
  2. What happens to PWM resolution if you shrink `ARR` from `999` to `9`?
  3. Why can a DC motor spin continuously with PWM while a servo moves to a fixed angle?
