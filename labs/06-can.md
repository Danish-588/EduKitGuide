# Module 06 — CAN Bus (Loopback, Bench-to-Bench Control & ID Filtering)

**Hardware:** STM32 `CAN1` + 3.3 V CAN Transceiver (`SN65HVD230`) + bench-to-bench `CANH`/`CANL` cable + `120 Ω` termination jumper (installed **only** on the two end nodes of the bus).

**500 kbps Bit Timing Reference:**
- `APB1 = 42 MHz` → `PSC = 6`, `BS1 = 11 TQ`, `BS2 = 2 TQ`, `SJW = 1 TQ` → $42\text{ MHz} / (6 \times 14) = 500\text{ kbps}$.
- `APB1 = 45 MHz` → `PSC = 6`, `BS1 = 12 TQ`, `BS2 = 2 TQ`, `SJW = 1 TQ` → $45\text{ MHz} / (6 \times 15) = 500\text{ kbps}$.

---

## Expt 6.1 — Single-Board CAN Loopback Self-Test

- **Aim:** Verify CAN initialization, bit timing, acceptance filters, and RX FIFO0 interrupts on a **single board** before wiring two benches together.
- **CubeIDE Setup:**
  1. **Connectivity → CAN1:** Check `Activated`, set `500 kbps` bit timing above, set `Operating Mode = Loopback`.
  2. **NVIC Settings:** Enable **`CAN1 RX0 interrupts`**.
- **Core Code:**
  ```c
  CAN_RxHeaderTypeDef rx_hdr;
  uint8_t             rx_data[8];
  volatile uint32_t   rx_count = 0;

  static void CAN_StartAcceptAll(void) {
      CAN_FilterTypeDef f = {0};
      f.FilterBank           = 0;
      f.FilterMode           = CAN_FILTERMODE_IDMASK;
      f.FilterScale          = CAN_FILTERSCALE_32BIT;
      f.FilterIdHigh         = 0x0000;
      f.FilterMaskIdHigh     = 0x0000; // Accept all IDs
      f.FilterFIFOAssignment = CAN_RX_FIFO0;
      f.FilterActivation     = ENABLE;

      HAL_CAN_ConfigFilter(&hcan1, &f); // Mandatory on STM32 bxCAN!
      HAL_CAN_Start(&hcan1);
      HAL_CAN_ActivateNotification(&hcan1, CAN_IT_RX_FIFO0_MSG_PENDING);
  }

  static void CAN_SendFrame(uint16_t std_id, const uint8_t *data, uint8_t len) {
      CAN_TxHeaderTypeDef tx_hdr = {0};
      uint32_t mailbox;
      tx_hdr.StdId = std_id;
      tx_hdr.IDE   = CAN_ID_STD;
      tx_hdr.RTR   = CAN_RTR_DATA;
      tx_hdr.DLC   = len;
      HAL_CAN_AddTxMessage(&hcan1, &tx_hdr, (uint8_t *)data, &mailbox);
  }

  void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan) {
      if (hcan == &hcan1) {
          HAL_CAN_GetRxMessage(hcan, CAN_RX_FIFO0, &rx_hdr, rx_data);
          rx_count++;
      }
  }

  /* Call CAN_StartAcceptAll() before while (1); send every 500 ms */
  uint8_t payload[4] = { 'T', 'E', 'S', 'T' };
  CAN_SendFrame(0x123, payload, 4);
  HAL_Delay(500);
  ```
- **Expected Output:** In **Live Expressions**, `rx_count` increments every 500 ms, `rx_hdr.StdId == 0x123`, and `rx_data` contains `"TEST"`.
- **Task:** Comment out `HAL_CAN_ConfigFilter()` once to see that `rx_count` stays `0` — remembering why filter setup is mandatory on STM32.

---

## Expt 6.2 — Bench-to-Bench Remote Switch & LED Control

- **Aim:** Connect two STM32 kits over CAN so pressing a switch on Bench A toggles LEDs on Bench B (and vice versa).
- **CubeIDE Setup:**
  1. Change `CAN1` `Operating Mode` from `Loopback` → **`Normal`**.
  2. Connect Bench A ↔ Bench B via the CAN cable and install **`120R TERM`** jumpers on both boards.
  3. Enable `SW1` (EXTI, Module 01) and `LED0` (`GPIO_Output`).
- **Core Code:**
  ```c
  volatile uint8_t send_toggle_flag = 0;
  volatile uint8_t can_rx_flag      = 0;

  /* In EXTI callback (debounced): set send_toggle_flag = 1 */
  /* In CAN RX0 callback: read frame and set can_rx_flag = 1 */

  /* Inside while (1) */
  if (send_toggle_flag) {
      send_toggle_flag = 0;
      uint8_t cmd[1] = { 0x01 };
      CAN_SendFrame(0x200, cmd, 1);
  }
  if (can_rx_flag) {
      can_rx_flag = 0;
      if (rx_hdr.StdId == 0x200 && rx_data[0] == 0x01) {
          HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
      }
  }
  ```
- **Expected Output:** Pressing `SW1` on either kit toggles `LED0` on the *other* bench immediately.
- **Task:** Add a second button (`SW2`) or the proximity sensor (`PROX_IN`) to send a distinct command byte (`0x02`) that blinks all 8 LEDs on the receiving bench.

---

## Expt 6.3 — Bench-to-Bench Sensor-to-Actuator over CAN

- **Aim:** Transmit live analog sensor readings (`ADC`) from Bench A over CAN to smoothly drive a Servo or DC Motor (`PWM`) on Bench B.
- **CubeIDE Setup:** Same `Normal` CAN setup + `ADC1` (Module 03) on Bench A + `TIM2_CH1` Servo or `TIM3_CH2` Motor (Module 02) on Bench B.
- **Core Code:**
  ```c
  /* Bench A (Sender — every 50 ms): pack 12-bit ADC value into 2 bytes */
  uint16_t raw = ADC_ReadOnce();
  uint8_t  pkt[2] = { (uint8_t)(raw >> 8), (uint8_t)(raw & 0xFF) };
  CAN_SendFrame(0x301, pkt, 2);

  /* Bench B (Receiver — inside if (can_rx_flag)) */
  if (rx_hdr.StdId == 0x301 && rx_hdr.DLC == 2) {
      uint16_t remote_adc = ((uint16_t)rx_data[0] << 8) | rx_data[1];
      uint8_t  angle      = (uint8_t)(((uint32_t)remote_adc * 180) / 4095);
      Servo_SetAngle(angle);
  }
  ```
- **Expected Output:** Turning the potentiometer on Bench A smoothly sweeps the servo arm (or varies DC motor speed) on Bench B across the room.
- **Task:** Send an acknowledgment CAN frame (`0x302`) back from Bench B with its current servo angle and print it on Bench A's FTDI UART terminal.

---

## Expt 6.4 — Multi-Node CAN Bus with Hardware ID Filtering

- **Aim:** Connect 3+ kits on one shared daisy-chain CAN bus and configure STM32's hardware filter so each bench only triggers an interrupt for its own assigned `StdId`.
- **CubeIDE Setup:** Daisy-chain 3 kits (`CAN IN` / `CAN OUT`), keep **`120R TERM` ON only at the two ends** (middle bench jumper OFF!).
- **Core Code (Exact 11-bit Standard ID Filter):**
  ```c
  #define MY_CAN_ID  0x102  // Set 0x101 on Bench 1, 0x102 on Bench 2, 0x103 on Bench 3

  CAN_FilterTypeDef f = {0};
  f.FilterBank           = 0;
  f.FilterMode           = CAN_FILTERMODE_IDMASK;
  f.FilterScale          = CAN_FILTERSCALE_32BIT;
  f.FilterIdHigh         = (MY_CAN_ID << 5); // 11-bit StdId sits in bits [15:5]
  f.FilterMaskIdHigh     = (0x7FF << 5);     // Match all 11 bits strictly
  f.FilterFIFOAssignment = CAN_RX_FIFO0;
  f.FilterActivation     = ENABLE;
  HAL_CAN_ConfigFilter(&hcan1, &f);
  ```
- **Expected Output:** Bench 1 transmits to `0x102` and `0x103`; Bench 2's RX callback fires **only** for `0x102` (hardware silently drops `0x103` with zero CPU overhead).
- **Task:** Configure the filter mask (`0x7F0 << 5`) so a node accepts a *range* of IDs (`0x100`–`0x10F`) while rejecting everything else (`0x200+`).

---

## Key HAL APIs & Quick Checks

| API | Purpose |
| :--- | :--- |
| `HAL_CAN_ConfigFilter` | Enable hardware acceptance filter (required before RX works) |
| `HAL_CAN_Start` / `ActivateNotification` | Join CAN bus and enable RX FIFO0 interrupts |
| `HAL_CAN_AddTxMessage` / `GetRxMessage` | Transmit and receive 0–8 byte CAN frames |

- **Common Pitfalls:** Lone board stuck retrying in `Normal` mode because nobody sends a CAN ACK (use `Loopback` for 1 board) · Missing `<< 5` shift in `FilterIdHigh` / `FilterMaskIdHigh` · Wrong termination (powered-off bus resistance between `CANH` and `CANL` should read **~60 Ω**).
- **Viva:** Why does a lower CAN ID (`0x100`) win arbitration over a higher ID (`0x200`)? · Why do we terminate only the two physical ends of a CAN bus with 120 Ω?
