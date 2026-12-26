# Lab 04 — UART: PC Serial Console & External Serial Device (IMU / Peer Board)

**Goal:** Configure STM32 USART peripherals for asynchronous serial communication—streaming live telemetry to a PC terminal and receiving/parsing asynchronous packets from a UART IMU or a second STM32 kit.

---

## Hardware Block

- **PC Console (`USART2`):** Built into Nucleo-F446RE via ST-Link Virtual COM Port (`PA2` TX, `PA3` RX — no extra wiring)
- **External Serial Link (`USART1` or `UART4`):** Connected to either:
  - A **UART IMU** (e.g., WT61 / GY-25 / BNO055 in UART mode), **or**
  - A **neighboring kit** (`TX ↔ RX`, `RX ↔ TX`, and **common `GND`**)

---

## STM32CubeIDE (`.ioc`) Setup

1. **Connectivity → USART2** (PC Console):
   - Mode: `Asynchronous`
   - Baud Rate: `115200 Bits/s`, Word Length: `8 Bits`, Parity: `None`, Stop Bits: `1`
   - **NVIC Settings:** Enable `USART2 global interrupt`
2. **Connectivity → USART1** (External IMU / Peer Board):
   - Mode: `Asynchronous`, match device baud rate (typically `9600` or `115200`)
   - **NVIC Settings:** Enable `USART1 global interrupt`
3. *(For float `printf` / `snprintf`)* Go to `Project Properties → C/C++ Build → Settings → MCU/MPU Settings` and check **Use float with printf from newlib-nano** (`-u _printf_float`).

---

## Key HAL APIs

| Function | Purpose |
| :--- | :--- |
| `HAL_UART_Transmit(&huart2, buf, len, timeout)` | Blocking transmit to PC or peer device |
| `HAL_UARTEx_ReceiveToIdle_IT(&huart, buf, max_len)` | Non-blocking RX — fires callback when buffer fills **or** serial line goes idle (handles variable-length packets cleanly!) |
| `HAL_UARTEx_RxEventCallback(huart, Size)` | ISR callback giving exact byte count `Size` received |

---

## Minimal Reference Code

### Non-Blocking Command Console + Packet Reception

```c
#include <stdio.h>
#include <string.h>

uint8_t           rx_buf[64];
volatile uint16_t rx_len  = 0;
volatile uint8_t  rx_done = 0;

/* ISR Callback — keep it short! Copy/flag only, process in while (1) */
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size) {
    if (huart == &huart2) {
        rx_len = (Size < sizeof(rx_buf) - 1) ? Size : (sizeof(rx_buf) - 1);
        rx_buf[rx_len] = '\0';
        rx_done = 1;
        HAL_UARTEx_ReceiveToIdle_IT(&huart2, rx_buf, sizeof(rx_buf) - 1);
    }
}

/* Before while (1): arm reception once */
HAL_UARTEx_ReceiveToIdle_IT(&huart2, rx_buf, sizeof(rx_buf) - 1);

/* Inside while (1) */
if (rx_done) {
    rx_done = 0;
    if (strncmp((char *)rx_buf, "LED ON", 6) == 0) {
        HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
    } else if (strncmp((char *)rx_buf, "LED OFF", 7) == 0) {
        HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);
    }
    char reply[80];
    int n = snprintf(reply, sizeof(reply), "OK (%u bytes): %s\r\n", rx_len, (char *)rx_buf);
    HAL_UART_Transmit(&huart2, (uint8_t *)reply, n, 100);
}
```

### Parsing a UART IMU / Peer Packet (on `USART1`)

- Arm `HAL_UARTEx_ReceiveToIdle_IT(&huart1, imu_buf, sizeof(imu_buf));`
- In `while (1)` when `imu_ready` is set, validate the frame header (e.g., `0x55 0x53` for WT61 angle frame or an ASCII CSV line like `ROLL,PITCH,YAW\n`), unpack the bytes, and forward a formatted line to `USART2` so students see live orientation on the PC terminal.

---

## Explore: See It → Try It → Change It

1. **See It:** Open CoolTerm/PuTTY at `115200 8-N-1`. Send `LED ON` and `LED OFF` and confirm both the LED and the `OK` echo.
2. **Try It (Telemetry Stream):** Stream Lab 03's ADC reading every 500 ms (`ADC=2048, V=1.65V\r\n`). Deliberately change the PC terminal baud rate to `9600` to see what framing/baud mismatch garbage looks like.
3. **Change It:**
   - **Command-to-Actuator:** Add commands `SERVO=90` and `MOTOR=60` using `atoi()` to control Lab 02 actuators from the keyboard.
   - **IMU / Peer Link:** Connect a UART IMU (or pair two kits over `USART1` `TX↔RX` + `GND`) so tilting the IMU (or pressing Bench A's button) drives Bench B's servo/LEDs.
   - *(Stretch)* Switch `USART1_RX` to **DMA (`HAL_UARTEx_ReceiveToIdle_DMA`)** for high-rate IMU streams with zero per-byte interrupts.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - Calling `HAL_UART_Transmit(..., HAL_MAX_DELAY)` *inside* `HAL_UARTEx_RxEventCallback()` blocks inside an ISR and breaks other interrupts. Set a flag and transmit from `while (1)`.
  - Forgetting to re-arm `HAL_UARTEx_ReceiveToIdle_IT()` after the first packet arrives (reception works exactly once, then goes silent).
  - Swapped `TX`/`RX` wires or missing common `GND` between two boards / IMU.
  - Sending `sizeof(buf)` instead of `strlen(buf)` prints trailing NULs or old characters.
- **Viva Checks:**
  1. UART has no clock wire — how does the receiver know when to sample each bit?
  2. Why is `HAL_UARTEx_ReceiveToIdle_IT()` much easier for variable-length messages than fixed-size `HAL_UART_Receive_IT()`?
  3. How does adding DMA to UART RX change CPU load when an IMU streams at 100 Hz?
