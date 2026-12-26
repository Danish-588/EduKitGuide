# Lab 00 — Getting Started with STM32CubeIDE

**Goal:** Go from plugging in the Nucleo-F446RE kit to flashing code, inspecting live variables over SWD, and viewing serial output on a PC.

---

## 1. Toolchain Needed

- **STM32CubeIDE** (includes CubeMX graphical configurator, GCC ARM toolchain, and ST-Link debugger)
- **Serial Terminal:** CoolTerm, PuTTY, Tera Term, or VS Code Serial Monitor (`115200 8-N-1`)
- **Hardware:** Kit powered via USB (or 5 V supply when driving motors/servos)

---

## 2. Project Workflow (Every Lab)

1. **Create / Import Project:**
   - New project: `File → New → STM32 Project` → select **Board Selector → NUCLEO-F446RE** (or MCU `STM32F446RET6`).
   - Existing starter: `File → Import → General → Existing Projects into Workspace`.
2. **Configure Peripherals (`.ioc` file):**
   - Pick pins & peripheral settings in CubeMX, then press **`Ctrl + S`** to auto-generate initialization code.
3. **Write Code ONLY Inside User Blocks:**
   - Place all code between `/* USER CODE BEGIN ... */` and `/* USER CODE END ... */` comments so regenerating `.ioc` never erases your work.
4. **Build & Run:**
   - **Hammer icon (`Ctrl + B`):** Compile and check for 0 errors.
   - **Play icon (Run):** Flash `.elf` over ST-Link and execute.
   - **Bug icon (Debug):** Flash and halt at `main()` for breakpoints and live variable inspection.

---

## 3. Debugging Essentials (Use This in Every Lab)

| Feature | Where to Find It | Why It Matters |
| :--- | :--- | :--- |
| **Live Expressions** | Debug perspective → `Live Expressions` tab | Watch `global` / `volatile` variables (ADC counts, button counters, IMU angles) update in real time *without* pausing the MCU |
| **Breakpoints & Step** | Double-click line margin; `F5` (Step Into), `F6` (Step Over), `F8` (Resume) | Verify ISR triggers (EXTI, UART, CAN) and inspect received buffers |
| **SFRs (Registers)** | Debug perspective → `SFRs` tab | Peek directly at `GPIOx->ODR`, `TIMx->CCR1`, `ADC1->DR` to connect HAL calls to hardware registers |
| **ST-Link VCP** | PC Device Manager / `/dev/ttyACM*` | Nucleo-F446RE routes `USART2` (`PA2`/`PA3`) through the onboard ST-Link USB—no extra USB-to-TTL adapter needed |

---

## 4. Clock Reference (Used Across This Manual)

Unless stated otherwise, examples assume a standard **84 MHz** system clock (`SYSCLK = 84 MHz`, `APB1 = 42 MHz` → APB1 Timers = `84 MHz`, `APB2 = 84 MHz` → APB2 Timers = `84 MHz`).
For **Lab 06 (CAN)**, check your actual `APB1` clock in the **Clock Configuration** tab (`42 MHz` or `45 MHz`) before setting the CAN prescaler.
