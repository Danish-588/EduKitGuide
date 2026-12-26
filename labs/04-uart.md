# Module 04 — UART (FTDI PC Terminal, Command Control & IMU / Peer Link)

**Hardware:** FTDI USB-to-Serial converter wired to an STM32 UART (e.g., `UART4` or `USART1`: `MCU_TX → FTDI_RX`, `MCU_RX → FTDI_TX`, `GND ↔ GND`), plus optional second UART for a UART IMU or second STM32 board. *(On a bare Nucleo-F446RE, `USART2` also works out-of-the-box via ST-Link VCP.)*

---

## Expt 4.1 — Send & Receive Data with a PC via FTDI

- **Aim:** Transmit periodic messages from STM32 to a PC serial terminal (CoolTerm / PuTTY) over an FTDI adapter, and echo back any byte typed on the PC.
- **CubeIDE Setup:**
  1. **Connectivity → UART4** (or your FTDI UART): `Mode = Asynchronous`, `115200 Bits/s`, `8 Bits`, `Parity = None`, `Stop Bits = 1`.
  2. *(For float `snprintf`)* `Project Properties → C/C++ Build → Settings → MCU/MPU Settings` → enable **Use float with printf from newlib-nano**.
- **Core Code:**
  ```c
  #include <stdio.h>
  #include <string.h>

  uint32_t counter = 0;
  char     tx_msg[48];
  uint8_t  rx_byte = 0;

  /* Inside while (1) */
  int n = snprintf(tx_msg, sizeof(tx_msg), "Hello PC from STM32: %lu\r\n", counter++);
  HAL_UART_Transmit(&huart4, (uint8_t *)tx_msg, (uint16_t)n, 100);

  /* Non-infinite short poll to echo a typed character */
  if (HAL_UART_Receive(&huart4, &rx_byte, 1, 500) == HAL_OK) {
      int m = snprintf(tx_msg, sizeof(tx_msg), "Echo: %c\r\n", rx_byte);
      HAL_UART_Transmit(&huart4, (uint8_t *)tx_msg, (uint16_t)m, 100);
  }
  ```
- **Expected Output:** CoolTerm/PuTTY (`115200 8-N-1`) prints incrementing `Hello PC from STM32` lines; typing any character prints `Echo: <char>`.
- **Task:** Stream live ADC voltage from Module 03 (`ADC=2048, V=1.65V\r\n`), then deliberately switch CoolTerm to `9600` baud to see baud-mismatch framing garbage.

---

## Expt 4.2 — Interrupt-Driven PC Command Control (`ReceiveToIdle_IT`)

- **Aim:** Receive variable-length text commands from the PC **without polling** using Idle-Line Interrupts (`HAL_UARTEx_ReceiveToIdle_IT`) and control onboard hardware.
- **CubeIDE Setup:** In `UART4` → **NVIC Settings**, check **`UART4 global interrupt` → Enabled**.
- **Core Code:**
  ```c
  uint8_t           rx_buf[64];
  volatile uint16_t rx_len  = 0;
  volatile uint8_t  rx_flag = 0;

  void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size) {
      if (huart == &huart4) {
          rx_len = (Size < sizeof(rx_buf) - 1) ? Size : (sizeof(rx_buf) - 1);
          rx_buf[rx_len] = '\0';
          rx_flag = 1;
          HAL_UARTEx_ReceiveToIdle_IT(&huart4, rx_buf, sizeof(rx_buf) - 1);
      }
  }

  /* Before while (1) */
  HAL_UARTEx_ReceiveToIdle_IT(&huart4, rx_buf, sizeof(rx_buf) - 1);

  /* Inside while (1) */
  if (rx_flag) {
      rx_flag = 0;
      if (strncmp((char *)rx_buf, "LED ON", 6) == 0)
          HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
      else if (strncmp((char *)rx_buf, "LED OFF", 7) == 0)
          HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);

      char ack[80];
      int n = snprintf(ack, sizeof(ack), "RX(%u): %s\r\n", rx_len, (char *)rx_buf);
      HAL_UART_Transmit(&huart4, (uint8_t *)ack, (uint16_t)n, 100);
  }
  ```
- **Expected Output:** Sending `LED ON` or `LED OFF` from CoolTerm toggles `LED0` instantly and prints `RX(...): LED ON`.
- **Task:** Add `SERVO=90` and `MOTOR=70` commands using `atoi((char *)&rx_buf[6])` to drive Module 02 actuators from the PC.

---

## Expt 4.3 — Talking to a UART IMU (or Board-to-Board Link)

- **Aim:** Use a second hardware UART (`USART1`) to receive structured packets from a **UART IMU** (or a neighboring STM32 kit) and forward parsed values to the PC via FTDI (`UART4`).
- **CubeIDE Setup:**
  1. Enable **`USART1`** (`Asynchronous`, match IMU/peer baud — e.g., `9600` or `115200`) + enable `USART1 global interrupt`.
  2. Wire `USART1_TX ↔ Peer/IMU_RX`, `USART1_RX ↔ Peer/IMU_TX`, and **`GND ↔ GND`**.
- **Core Code (Packet Forwarding / Parsing Skeleton):**
  ```c
  uint8_t           imu_buf[32];
  volatile uint16_t imu_len  = 0;
  volatile uint8_t  imu_flag = 0;

  /* Arm before while (1) */
  HAL_UARTEx_ReceiveToIdle_IT(&huart1, imu_buf, sizeof(imu_buf));

  /* Extend HAL_UARTEx_RxEventCallback for &huart1 to set imu_flag = 1 and re-arm */
  /* Inside while (1) */
  if (imu_flag) {
      imu_flag = 0;
      /* Option A (UART IMU binary frame, e.g. WT61 header 0x55 0x53): unpack roll/pitch/yaw */
      /* Option B (Peer board ASCII): parse "BTN1" / "ADC=1234" and actuate LED/Servo */
      HAL_UART_Transmit(&huart4, imu_buf, imu_len, 100); // Forward raw/parsed data to PC
  }
  ```
- **Expected Output:** Tilting the UART IMU (or pressing `SW1` on Board A) produces live parsed readings on Board B's PC terminal / LEDs.
- **Task:** Map the IMU's pitch/roll angle (`-90°..+90°`) to control the SG90 servo (`0°..180°`) as a live tilt indicator.

---

## Expt 4.4 — *(Bonus)* UART Reception with DMA

- **Aim:** Offload continuous UART RX from the CPU to the DMA controller so high-rate streams never drop bytes.
- **CubeIDE Setup:** Under `UART4 → DMA Settings`, add **`UART4_RX`** (`Circular`, `Peripheral To Memory`, Memory Increment = checked).
- **Core Code:** Replace `HAL_UARTEx_ReceiveToIdle_IT(...)` with **`HAL_UARTEx_ReceiveToIdle_DMA(&huart4, rx_buf, sizeof(rx_buf) - 1)`** (and disable half-transfer interrupt via `__HAL_DMA_DISABLE_IT(huart4.hdmarx, DMA_IT_HT);` if you only want full/idle callbacks).
- **Expected Output:** Identical PC echo/command behavior, but the CPU receives **one** interrupt per complete packet instead of one per byte.

---

## Key HAL APIs & Quick Checks

| API | Purpose |
| :--- | :--- |
| `HAL_UART_Transmit` / `HAL_UART_Receive` | Blocking send/receive |
| `HAL_UARTEx_ReceiveToIdle_IT` | Non-blocking variable-length packet RX (interrupt) |
| `HAL_UARTEx_ReceiveToIdle_DMA` | Non-blocking variable-length packet RX (DMA) |

- **Common Pitfalls:** Swapped `TX`/`RX` on FTDI or missing common `GND` · Calling blocking `HAL_UART_Transmit(..., HAL_MAX_DELAY)` inside `RxEventCallback` · Forgetting to re-arm `ReceiveToIdle_IT` after the first packet · Using `sizeof(buf)` instead of `strlen(buf)` when transmitting strings.
- **Viva:** Why does FTDI need `TX → RX` crossover? · What is an "Idle Line" event in STM32 UART?
