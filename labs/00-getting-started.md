# Module 00 — Getting Started with STM32CubeIDE

**Goal:** Set up STM32CubeIDE, flash your first project over ST-Link, monitor variables in Live Expressions, and connect a PC serial terminal via FTDI.

---

## 1. Software Needed

- **STM32CubeIDE** (CubeMX configurator + GCC ARM compiler + ST-Link debugger)
- **Serial Terminal:** CoolTerm, PuTTY, or Tera Term (`115200 baud, 8-N-1, Flow Control: None`)

---

## 2. Standard Workflow (Used in Every Experiment)

1. **Create / Open Project:** `File → New → STM32 Project` → choose your STM32F446 part / Nucleo-F446RE (or import a starter project via `File → Import → Existing Projects into Workspace`).
2. **Configure `.ioc`:** Set pins & peripheral parameters in CubeMX, then press **`Ctrl + S`** to generate initialization code.
3. **Add User Code:** Write code strictly inside `/* USER CODE BEGIN ... */` and `/* USER CODE END ... */` blocks so regenerating `.ioc` preserves your work.
4. **Build (`Ctrl + B`) → Run / Debug:**
   - **Run:** Flashes and starts execution immediately.
   - **Debug:** Flashes and halts at `main()` so you can inspect variables, set breakpoints, and step line by line.

---

## 3. Essential Debug & Verification Tools

| Tool | How to Use It | When to Use It |
| :--- | :--- | :--- |
| **Live Expressions** | Debug view → `Live Expressions` → add global `volatile` variable | Watch button counters, ADC values, or CAN/UART flags update live |
| **SFRs Window** | Debug view → `SFRs` | Inspect actual hardware registers (`GPIOx->ODR`, `TIMx->CCR1`, `ADC1->DR`) |
| **FTDI + Serial Terminal** | Connect FTDI USB-to-Serial (`TX ↔ RX`, `RX ↔ TX`, `GND ↔ GND`), select COM port at `115200 8-N-1` | Print telemetry, send PC commands, view I²C scan or IMU data |

---

## 4. Reference Clock Assumptions

Timer and CAN formulas in this manual assume:
- `SYSCLK = 84 MHz`, `APB1 = 42 MHz` (`APB1 Timers = 84 MHz`), `APB2 = 84 MHz` (`APB2 Timers = 84 MHz`).
- Always double-check the **Clock Configuration** tab in CubeIDE before calculating timer or CAN prescalers.
