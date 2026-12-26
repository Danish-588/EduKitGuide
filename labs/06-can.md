# Lab 06 — CAN Bus: Bench-to-Bench Multi-Node Networking

**Goal:** Use STM32's hardware `bxCAN` controller and onboard CAN transceiver to network multiple lab kits over a differential 2-wire bus—sending sensor/button commands from one bench to actuate peripherals on another.

---

## Hardware Block

- **STM32 `CAN1`** (`PA11`/`PA12` or `PB8`/`PB9` depending on carrier pinout)
- **CAN Transceiver:** `3.3 V` transceiver (e.g., `SN65HVD230`) converting `CAN_TX`/`CAN_RX` to differential `CANH`/`CANL`
- **Daisy-Chain Ports:** `CAN IN` / `CAN OUT` + **`120R TERM` jumper** (installed **only** on the two outermost boards of the chain!)

---

## STM32CubeIDE (`.ioc`) Setup

1. **Connectivity → CAN1:** Check **Activated**.
2. **Bit Timing (`500 kbps`):** Verify `APB1 Peripheral Clock` in Clock Configuration:
   - If `APB1 = 42 MHz`: `Prescaler = 6`, `BS1 = 11 Times`, `BS2 = 2 Times`, `SJW = 1 Time` → $42\text{ MHz} / (6 \times (1 + 11 + 2)) = 500\text{ kbps}$.
   - If `APB1 = 45 MHz`: `Prescaler = 6`, `BS1 = 12 Times`, `BS2 = 2 Times`, `SJW = 1 Time` → $45\text{ MHz} / (6 \times (1 + 12 + 2)) = 500\text{ kbps}$.
3. **Operating Mode:**
   - Start in **`Loopback`** for 5 minutes to self-test a single board without cables!
   - Switch to **`Normal`** once two or more kits are wired together.
4. **NVIC Settings:** Enable **`CAN1 RX0 interrupts`**.

---

## Key HAL APIs

| Function | Purpose |
| :--- | :--- |
| `HAL_CAN_ConfigFilter(&hcan1, &filter)` | **Mandatory** — configures hardware acceptance filters (without this, RX FIFO receives nothing!) |
| `HAL_CAN_Start(&hcan1)` | Leaves initialization mode and joins the CAN bus |
| `HAL_CAN_ActivateNotification(&hcan1, CAN_IT_RX_FIFO0_MSG_PENDING)` | Enables RX FIFO0 interrupt callback |
| `HAL_CAN_AddTxMessage(&hcan1, &txHdr, data, &mailbox)` | Queues a 0–8 byte CAN frame for transmission |
| `HAL_CAN_GetRxMessage(&hcan1, CAN_RX_FIFO0, &rxHdr, data)` | Reads incoming frame header (`StdId`, `DLC`) and payload |

---

## Minimal Reference Code

```c
CAN_RxHeaderTypeDef rx_hdr;
uint8_t             rx_data[8];
volatile uint8_t    can_rx_flag = 0;

/* 1. Accept-All Filter Setup (required before HAL_CAN_Start!) */
static void CAN_StartWithFilter(void) {
    CAN_FilterTypeDef f = {0};
    f.FilterBank           = 0;
    f.FilterMode           = CAN_FILTERMODE_IDMASK;
    f.FilterScale          = CAN_FILTERSCALE_32BIT;
    f.FilterIdHigh         = 0x0000;
    f.FilterMaskIdHigh     = 0x0000; // 0x0000 mask = accept all IDs
    f.FilterFIFOAssignment = CAN_RX_FIFO0;
    f.FilterActivation     = ENABLE;

    HAL_CAN_ConfigFilter(&hcan1, &f);
    HAL_CAN_Start(&hcan1);
    HAL_CAN_ActivateNotification(&hcan1, CAN_IT_RX_FIFO0_MSG_PENDING);
}

/* 2. Send a Standard 11-bit Frame */
static void CAN_Send(uint16_t std_id, uint8_t *payload, uint8_t len) {
    CAN_TxHeaderTypeDef tx_hdr = {0};
    uint32_t mailbox;
    tx_hdr.StdId = std_id;
    tx_hdr.IDE   = CAN_ID_STD;
    tx_hdr.RTR   = CAN_RTR_DATA;
    tx_hdr.DLC   = len;
    HAL_CAN_AddTxMessage(&hcan1, &tx_hdr, payload, &mailbox);
}

/* 3. RX Interrupt Callback */
void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan) {
    if (hcan == &hcan1) {
        HAL_CAN_GetRxMessage(hcan, CAN_RX_FIFO0, &rx_hdr, rx_data);
        can_rx_flag = 1;
    }
}

/* Inside while (1): handle received command */
if (can_rx_flag) {
    can_rx_flag = 0;
    if (rx_hdr.StdId == 0x1A3 && rx_data[0] == 'S') {
        Servo_SetAngle(rx_data[1]); // Remote servo angle from peer kit!
    }
}
```

---

## Explore: See It → Try It → Change It

1. **See It (Single-Board Loopback First):** Set Mode = `Loopback`, call `CAN_Send(0x1A3, ...)`, and confirm `HAL_CAN_RxFifo0MsgPendingCallback()` fires with your exact `rx_data` in **Live Expressions**.
2. **Try It (Bench-to-Bench Control):** Switch to `Normal` mode, link Bench A and Bench B with the CAN cable (ensure `120R TERM` is ON at both ends).
   - Press `BTN1` (or trigger `PROX_IN`) on Bench A → Bench B toggles its LEDs or moves its Servo/Motor.
3. **Change It:**
   - **Live Sensor Broadcast:** Stream Bench A's ADC value (`2 bytes`) every 100 ms over CAN so Bench A's potentiometer smoothly controls Bench B's servo in real time.
   - **Hardware ID Filtering:** Connect **3 benches** on one daisy-chain bus. Give each bench a unique ID (`0x101`, `0x102`, `0x103`) and configure `FilterIdHigh = (MY_ID << 5)` with `FilterMaskIdHigh = (0x7FF << 5)` so the STM32 hardware silently drops frames addressed to other benches before the CPU is ever interrupted.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - **No filter configured:** `bxCAN` defaults to blocking all messages; you *must* call `HAL_CAN_ConfigFilter()` with `ENABLE`.
  - **Missing ACK in Normal Mode:** A lone board in `Normal` mode with no second node on the bus will transmit forever waiting for a CAN ACK bit. Always test single boards in `Loopback` mode.
  - **Missing or excess `120 Ω` termination:** Measure resistance between `CANH` and `CANL` (power OFF) — a properly terminated 2-end bus reads **~60 Ω**.
  - **Bit-shift in 32-bit filter registers:** Standard 11-bit IDs sit in bits `[15:5]` of `FilterIdHigh`, so shift left by 5 (`id << 5`).
- **Viva Checks:**
  1. Why does CAN use differential signaling (`CANH`/`CANL`) instead of single-ended UART?
  2. If two benches transmit at the exact same instant (ID `0x100` vs. `0x200`), which one wins the bus and why?
  3. Why is hardware acceptance filtering useful on a busy automotive/robot CAN bus?
