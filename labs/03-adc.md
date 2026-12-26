# Lab 03 — ADC: Sampling Analog Sensors

**Goal:** Use STM32's 12-bit SAR ADC to sample real-world analog voltages, convert raw counts into physical units, and drive closed-loop actions on LEDs, motors, or servos.

---

## Hardware Block

- **Analog Inputs** (1 or more connected to `ADC1` channels, `0 V – 3.3 V` max):
  - **Potentiometer (`POT`)** — manual 0–3.3 V test voltage
  - **LDR Voltage Divider (`LDR`)** — ambient light level
  - **LM35 Temperature Sensor (`LM35`)** — powered from `5 V`, outputs `10 mV/°C` (`0.25 V` at 25 °C)

> **Hardware Rule:** STM32 ADC pins are **3.3 V max** (even 5 V-tolerant GPIOs lose 5 V tolerance in Analog mode). Never feed >3.3 V into an ADC input.

---

## STM32CubeIDE (`.ioc`) Setup

1. Open **Analog → ADC1**, enable your sensor channel (e.g., `IN0` on `PA0`).
2. **Parameter Settings:**
   - `Resolution`: `12 bits (15 ADC Clock cycles)` → counts `0` to `4095`
   - `Data Alignment`: `Right alignment`
   - `Continuous Conversion Mode`: `Disabled` (single-shot on demand)
   - `Sampling Time`: `84 Cycles` (longer sampling time = cleaner readings for high-impedance sensors like LDR/LM35)

---

## Key HAL APIs

| Function | Purpose |
| :--- | :--- |
| `HAL_ADC_Start(&hadc1)` | Triggers an ADC conversion |
| `HAL_ADC_PollForConversion(&hadc1, timeout)` | Waits until End-Of-Conversion (`EOC`) flag is set |
| `HAL_ADC_GetValue(&hadc1)` | Reads the 12-bit result (`0..4095`) from `ADC1->DR` |
| `HAL_ADC_Stop(&hadc1)` | Stops the ADC after single conversion |

---

## Minimal Reference Code

```c
volatile uint16_t adc_raw = 0;
volatile float    adc_volts = 0.0f;
volatile float    temp_c = 0.0f;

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
temp_c    = adc_volts * 100.0f; // For LM35: 10 mV/°C -> V * 100

/* Example: tie analog input straight to Lab 02 PWM (0..100%) */
uint32_t duty = ((uint32_t)adc_raw * 100) / 4095;
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, duty);

HAL_Delay(50);
```

---

## Explore: See It → Try It → Change It

1. **See It:** Start a Debug session, add `adc_raw` and `adc_volts` to **Live Expressions**, and turn the potentiometer (or cover the LDR / touch the LM35). Cross-check `adc_volts` with a multimeter on the pin.
2. **Try It (Noise & Averaging):** Watch the last 2–3 LSBs jitter on a steady sensor. Take the average of 16 samples in a `for` loop and observe how much cleaner the reading becomes.
3. **Change It:**
   - **Sensor-to-Actuator:** Map `POT` (`0..4095`) directly to SG90 servo angle (`0°..180°`) or DC motor speed.
   - **Hysteresis Trigger:** Use `LDR` or `LM35` to toggle an LED/relay with hysteresis (e.g., turn ON above `2.0 V`, turn OFF below `1.8 V`) so noise near the threshold doesn't cause rapid chattering.
   - *(Stretch)* Read **2 channels** (e.g., `POT` + `LM35`) using **Scan Mode + DMA** into a `uint16_t adc_buf[2]` array with zero CPU polling.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - Dividing by `4096` vs. `4095` or forgetting `float` cast: `(adc_raw * 3.3f) / 4095.0f` — integer division `adc_raw / 4095` always gives `0`!
  - Short sampling time (`3 Cycles`) on a high-impedance LDR divider causes inaccurate / drifting readings because the internal sample-and-hold capacitor doesn't finish charging.
- **Viva Checks:**
  1. What is the voltage resolution (1 LSB in mV) of a 12-bit ADC with a 3.3 V reference? *(Answer: $3300 / 4095 \approx 0.806\text{ mV}$.)*
  2. Why does adding hysteresis prevent relay/LED chattering around a threshold?
  3. When would you move from `HAL_ADC_PollForConversion()` to **ADC + DMA**?
