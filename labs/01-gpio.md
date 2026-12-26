# Lab 01 — GPIO: LEDs, Switch Debouncing & Proximity Sensor

**Goal:** Master STM32 digital outputs and inputs by driving LEDs, observing and fixing mechanical button bounce (Polling vs. EXTI), and reading a digital proximity sensor.

---

## Hardware Block

- **Outputs:** Onboard LEDs (`LED0`–`LED7`, e.g., `PC0`–`PC7`)
- **Inputs:**
  - Tactile Push Button (`BTN1`, active-low to `GND`)
  - Digital Proximity Sensor (`PROX_IN`, e.g., IR obstacle or NPN inductive module, digital `HIGH`/`LOW` output)

---

## STM32CubeIDE (`.ioc`) Setup

1. **LED pins:** Configure as `GPIO_Output` (Push-Pull, No pull, Low speed).
2. **Proximity sensor pin (`PROX_IN`):** Configure as `GPIO_Input` (enable `Pull-up` if open-collector NPN sensor; `No pull` if push-pull IR module).
3. **Push button (`BTN1`):**
   - **Part A (Polling):** `GPIO_Input`, `Pull-up`.
   - **Part B (Interrupt):** `GPIO_EXTIx`, Mode = `External Interrupt Mode with Falling edge trigger`, `Pull-up`.
   - Open **System Core → NVIC** and check **EXTI line interrupt → Enabled**.

---

## Key HAL APIs

| Function | Purpose |
| :--- | :--- |
| `HAL_GPIO_WritePin(port, pin, GPIO_PIN_SET/RESET)` | Drive an output pin HIGH or LOW |
| `HAL_GPIO_TogglePin(port, pin)` | Flip an output pin's state |
| `HAL_GPIO_ReadPin(port, pin)` | Read digital logic level (`0` or `1`) |
| `HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)` | User callback invoked automatically on EXTI edge |
| `HAL_GetTick()` | Returns milliseconds since reset (used for non-blocking debounce) |

---

## Minimal Reference Code

### Part A — Polling Input + Observing Switch Bounce

```c
/* Global volatile variables to watch in Live Expressions */
volatile uint32_t btn_count = 0;
volatile uint8_t  prox_detected = 0;

/* Inside while (1) */
if (HAL_GPIO_ReadPin(BTN1_GPIO_Port, BTN1_Pin) == GPIO_PIN_RESET) {
    btn_count++; // Watch how fast this jumps while held or bouncing!
    HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
}

/* Digital proximity sensor (assuming active-LOW detection) */
prox_detected = (HAL_GPIO_ReadPin(PROX_GPIO_Port, PROX_Pin) == GPIO_PIN_RESET);
HAL_GPIO_WritePin(LED1_GPIO_Port, LED1_Pin, prox_detected ? GPIO_PIN_SET : GPIO_PIN_RESET);
```

### Part B — EXTI Interrupt + Non-Blocking Debounce

```c
volatile uint32_t raw_edges = 0;
volatile uint32_t clean_presses = 0;
static uint32_t   last_press_ms = 0;

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == BTN1_Pin) {
        raw_edges++; // Counts every mechanical bounce!

        uint32_t now = HAL_GetTick();
        if ((now - last_press_ms) > 50) { // 50 ms debounce window
            last_press_ms = now;
            clean_presses++;
            HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
        }
    }
}
```

---

## Explore: See It → Try It → Change It

1. **See It:** Flash Part A. Press `BTN1` once and wave your hand in front of the proximity sensor. Watch `LED0` and `LED1` respond.
2. **Try It (Bounce & Polling Trap):**
   - In Part A, add `HAL_Delay(500);` inside `while (1)` to simulate busy work — notice how short button presses are completely missed.
   - Switch to Part B, open **Live Expressions**, and compare `raw_edges` vs. `clean_presses` over 10 presses. Notice how the mechanical button bounces while the proximity sensor produces clean edges.
3. **Change It:**
   - Wire `PROX_IN` to its own `GPIO_EXTI` line and build an **object counter**: each time an object passes the proximity sensor, increment a binary count displayed across `LED0`–`LED3` (`0` to `15`). Use `BTN1` to reset the count to `0`.
   - *(Optional Register Peek)* Toggle `LED0` once using `LED0_GPIO_Port->ODR ^= LED0_Pin;` and compare with `HAL_GPIO_TogglePin()`.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - Forgetting to enable the EXTI line in **NVIC** (code compiles, interrupt never fires).
  - Using `HAL_Delay()` inside `HAL_GPIO_EXTI_Callback()` — if `SysTick` has equal/lower priority than EXTI, the MCU deadlocks forever.
  - Floating input pin (no pull-up/pull-down) causing random phantom triggers.
- **Viva Checks:**
  1. Why do mechanical buttons bounce, and why is `HAL_GetTick()` preferred over `HAL_Delay()` inside an ISR?
  2. Why does STM32 share EXTI lines `5..9` and `10..15` across ports (e.g., `PA5` and `PB5` cannot both be EXTI simultaneously)?
  3. What is the difference between push-pull and open-drain GPIO modes?
