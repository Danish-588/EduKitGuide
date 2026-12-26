# Module 01 — GPIO (LEDs, Switch Hold/Toggle, Debouncing & Proximity Sensor)

**Hardware:** 8 LEDs (`LED0`–`LED7`, e.g., `PC0`–`PC7`), Push Button (`SW1`, active-low to `GND`), Digital Proximity Sensor (`PROX_IN`).

---

## Expt 1.1 — LED ON & Basic Blink

- **Aim:** Drive a single GPIO output pin HIGH/LOW to turn an LED ON and blink it at a fixed rate.
- **CubeIDE Setup:** Configure `LED0` (`PC0`) as `GPIO_Output` (Push-Pull, No pull, initial level `LOW`).
- **Core Code:**
  ```c
  /* Turn LED0 ON continuously first, then test blinking */
  HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
  HAL_Delay(500);
  HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);
  HAL_Delay(500);
  ```
- **Expected Output:** `LED0` blinks steadily at 1 Hz (500 ms ON, 500 ms OFF).
- **Task:** Change the blink to an asymmetric heartbeat (100 ms ON, 900 ms OFF) using `HAL_GPIO_TogglePin()`.

---

## Expt 1.2 — Creating Patterns with 8 LEDs

- **Aim:** Control an 8-LED bank (`PC0`–`PC7`) to generate sequential, alternating, and binary-counter patterns.
- **CubeIDE Setup:** Configure `PC0`–`PC7` as `GPIO_Output` (Push-Pull, initial `LOW`).
- **Core Code:**
  ```c
  static void LED8_WriteByte(uint8_t mask) {
      for (uint8_t i = 0; i < 8; i++) {
          GPIO_PinState s = (mask & (1U << i)) ? GPIO_PIN_SET : GPIO_PIN_RESET;
          HAL_GPIO_WritePin(GPIOC, (uint16_t)(1U << i), s);
      }
  }

  /* Inside while (1): Example — Left-to-Right Chaser */
  for (uint8_t i = 0; i < 8; i++) {
      LED8_WriteByte(1U << i);
      HAL_Delay(150);
  }
  ```
- **Expected Output:** A single lit LED sweeps cleanly from `LED0` to `LED7` and repeats.
- **Tasks:**
  1. Alternate odd and even LEDs (`0xAA` ↔ `0x55`) every 300 ms.
  2. Build a **bouncing (Knight Rider)** pattern: `LED0 → LED7 → LED0`.
  3. Build an **inward converging** pattern (`0x81 → 0x42 → 0x24 → 0x18`).

---

## Expt 1.3 — Switch Hold → LED ON (Polling Input)

- **Aim:** Read a push button in polling mode so the LED stays ON **only while the switch is held down**.
- **CubeIDE Setup:** Configure `SW1` as `GPIO_Input` with internal **`Pull-up`** (released = `HIGH`, pressed = `LOW`).
- **Core Code:**
  ```c
  /* Inside while (1) */
  if (HAL_GPIO_ReadPin(SW1_GPIO_Port, SW1_Pin) == GPIO_PIN_RESET) {
      HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);   // Held -> ON
  } else {
      HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET); // Released -> OFF
  }
  ```
- **Expected Output:** Pressing and holding `SW1` lights `LED0`; releasing turns `LED0` OFF immediately.
- **Task:** Invert the behavior (LED ON by default, OFF while held) and add a `HAL_Delay(400)` inside `while (1)` to see how polling feels sluggish when the CPU is busy.

---

## Expt 1.4 — Switch Toggle → LED Toggle + Debouncing (Polling → EXTI)

- **Aim:** Toggle an LED once per button press, observe mechanical **switch bounce**, and fix it cleanly with an External Interrupt (`EXTI`) + timestamp debounce.
- **CubeIDE Setup:**
  1. Change `SW1` from `GPIO_Input` to **`GPIO_EXTIx`**.
  2. Set GPIO mode = `External Interrupt Mode with Falling edge trigger`, `Pull-up`.
  3. Under **System Core → NVIC**, enable the corresponding **EXTI line interrupt**.
- **Core Code:**
  ```c
  volatile uint32_t raw_edges    = 0; // Watch this in Live Expressions!
  volatile uint32_t valid_press  = 0;
  static uint32_t   last_tick_ms = 0;

  void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
      if (GPIO_Pin == SW1_Pin) {
          raw_edges++; // Increments on every mechanical bounce

          uint32_t now = HAL_GetTick();
          if ((now - last_tick_ms) > 50) { // 50 ms debounce window
              last_tick_ms = now;
              valid_press++;
              HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
          }
      }
  }
  ```
- **Expected Output:** Each press of `SW1` cleanly flips `LED0` ON ↔ OFF. In **Live Expressions**, `raw_edges` often jumps by 2–6 per press while `valid_press` increments by exactly 1.
- **Tasks:**
  1. Temporarily remove the `> 50` debounce check and observe unreliable double-toggling.
  2. Make `SW1` toggle `LED0` even while `while (1)` runs the 8-LED chaser from Expt 1.2 (proving EXTI never misses presses).

---

## Expt 1.5 — Proximity Sensor as Digital Input

- **Aim:** Interface an IR or inductive proximity sensor as a digital GPIO input to detect objects and count detections.
- **CubeIDE Setup:** Configure `PROX_IN` as `GPIO_EXTIx` (Falling edge for active-LOW sensors; enable `Pull-up` if NPN open-collector) and enable its NVIC line.
- **Core Code:**
  ```c
  volatile uint8_t obj_count = 0;

  void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
      if (GPIO_Pin == PROX_Pin) {
          obj_count++;
          LED8_WriteByte(obj_count); // Show count in binary on LED0..LED7
      }
  }
  ```
- **Expected Output:** Passing a hand/object across the sensor increments the binary count displayed on the 8 LEDs without mechanical bounce.
- **Task:** Use `SW1` to reset `obj_count` back to `0` and light `LED7` as a "batch full" indicator once `obj_count >= 10`.

---

## Key HAL APIs & Quick Checks

| API | Purpose |
| :--- | :--- |
| `HAL_GPIO_WritePin` / `HAL_GPIO_TogglePin` | Set, clear, or flip an output pin |
| `HAL_GPIO_ReadPin` | Read digital input state (`GPIO_PIN_SET` / `RESET`) |
| `HAL_GPIO_EXTI_Callback` | ISR callback executed on configured edge |
| `HAL_GetTick` | Millisecond counter for non-blocking debounce |

- **Common Pitfalls:** Forgetting NVIC enable for EXTI · Calling `HAL_Delay()` inside an EXTI callback (deadlocks SysTick) · Leaving an input floating with no pull-up/pull-down.
- **Viva:** Why does a push button bounce while a proximity sensor usually doesn't? · Why can't `PA5` and `PB5` both be EXTI simultaneously on STM32?
