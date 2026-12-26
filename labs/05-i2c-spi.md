# Module 05 — I²C & SPI *(Optional / Combined Synchronous Buses)*

**Hardware:**
- **I²C (`I2C1`):** Any 3.3 V I²C slave (e.g., **MPU6050 IMU** `0x68`, **LM75/TMP102** temp sensor `0x48`, or **AT24Cxx** EEPROM `0x50`) with `4.7 kΩ` pull-ups on `SDA`/`SCL`.
- **SPI (`SPI1`):** Any 3.3 V SPI chip (e.g., **W25Qxx** Flash or **25AA160** EEPROM) + `GPIO_Output` Chip Select pin (`SPI_CS`, idle `HIGH`).

> **STM32 I²C Rule:** All `HAL_I2C_*` functions take the 7-bit address **left-shifted by 1** (`addr << 1`).

---

## Expt 5.1 — I²C Bus Scanner

- **Aim:** Scan every valid 7-bit I²C address (`0x08`–`0x77`) and print every responding device over UART to the PC.
- **CubeIDE Setup:**
  1. **Connectivity → I2C1:** `Mode = I2C`, `Standard Mode` (`100000 Hz`), `7-bit` address.
  2. Keep `UART4` / `USART2` enabled from Module 04 for PC output.
- **Core Code:**
  ```c
  for (uint8_t addr = 0x08; addr <= 0x77; addr++) {
      if (HAL_I2C_IsDeviceReady(&hi2c1, (uint16_t)(addr << 1), 2, 10) == HAL_OK) {
          char msg[32];
          int n = snprintf(msg, sizeof(msg), "Found I2C device: 0x%02X\r\n", addr);
          HAL_UART_Transmit(&huart4, (uint8_t *)msg, (uint16_t)n, 50);
      }
  }
  ```
- **Expected Output:** CoolTerm lists the exact 7-bit hex address(es) wired to `I2C1` (e.g., `0x68` for MPU6050 or `0x48` for LM75).
- **Task:** Connect a **second** I²C device onto the same `SDA`/`SCL` bus (e.g., sensor + I²C OLED `0x3C`) and verify the scanner detects both simultaneously.

---

## Expt 5.2 — Read an I²C Sensor (MPU6050 IMU / Digital Temp)

- **Aim:** Initialize an I²C sensor by writing its configuration register, then read live multi-byte measurement registers.
- **CubeIDE Setup:** Same `I2C1` setup as Expt 5.1.
- **Core Code (Example: MPU6050 `WHO_AM_I` + Accel X/Y/Z):**
  ```c
  #define MPU_ADDR  (0x68 << 1)
  uint8_t who_am_i = 0, wake = 0x00, raw[6];
  volatile int16_t ax = 0, ay = 0, az = 0;

  /* 1. Verify chip ID (reg 0x75 -> 0x68) and wake from sleep (reg 0x6B = 0x00) */
  HAL_I2C_Mem_Read(&hi2c1, MPU_ADDR, 0x75, I2C_MEMADD_SIZE_8BIT, &who_am_i, 1, 100);
  HAL_I2C_Mem_Write(&hi2c1, MPU_ADDR, 0x6B, I2C_MEMADD_SIZE_8BIT, &wake, 1, 100);

  /* Inside while (1): Burst-read 6 bytes starting at ACCEL_XOUT_H (0x3B) */
  if (HAL_I2C_Mem_Read(&hi2c1, MPU_ADDR, 0x3B, I2C_MEMADD_SIZE_8BIT, raw, 6, 100) == HAL_OK) {
      ax = (int16_t)((raw[0] << 8) | raw[1]);
      ay = (int16_t)((raw[2] << 8) | raw[3]);
      az = (int16_t)((raw[4] << 8) | raw[5]);
  }
  HAL_Delay(100);
  ```
- **Expected Output:** `who_am_i == 0x68`, and tilting the board smoothly changes `ax`, `ay`, `az` in **Live Expressions** (or PC UART).
- **Task:** Light `LED0` when the board tilts past ±45° (or if using an I²C temp sensor, light `LED0` when temperature exceeds `30 °C`).

---

## Expt 5.3 — SPI Chip ID Read (Full-Duplex + Manual `CS`)

- **Aim:** Configure STM32 `SPI1` in Master mode, toggle Chip Select (`CS`) manually, and read a known hardware ID from an SPI chip.
- **CubeIDE Setup:**
  1. **Connectivity → SPI1:** `Full-Duplex Master`, `Hardware NSS = Disable`, `8 Bits`, `MSB First`, `Prescaler = 16` (~5 MHz), `CPOL = Low`, `CPHA = 1 Edge` (Mode 0).
  2. Configure a free GPIO as `GPIO_Output` named `SPI_CS` with initial level **`HIGH`**.
- **Core Code (Example: W25Qxx SPI Flash JEDEC ID `0x9F`):**
  ```c
  uint8_t tx[4] = { 0x9F, 0x00, 0x00, 0x00 };
  uint8_t rx[4] = { 0 };

  HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_RESET); // Select chip
  HAL_SPI_TransmitReceive(&hspi1, tx, rx, 4, 100);
  HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);   // Deselect chip
  /* rx[1] = Manufacturer (e.g. 0xEF Winbond), rx[2] = Memory Type, rx[3] = Capacity */
  ```
- **Expected Output:** `rx[1..3]` match the chip datasheet in **Live Expressions** (never all `0x00` or all `0xFF`).
- **Task:** Probe `SCK` and `MOSI` on a DSO/logic analyzer and compare SPI clock speed (~5 MHz) against I²C `SCL` (100 kHz).

---

## Expt 5.4 — SPI Memory Write, Power-Cycle & Verify

- **Aim:** Persist data across board resets using external SPI EEPROM (`25AA160`) or SPI Flash (`W25Qxx`).
- **CubeIDE Setup:** Same `SPI1` + `SPI_CS` as Expt 5.3 + `SW1` (Module 01).
- **Procedure:**
  1. On boot, read `saved_count` from address `0x0000` and display it on LEDs or UART.
  2. Each time `SW1` is pressed, increment `saved_count`, send Write Enable (`WREN = 0x06`), write the new byte(s) (erasing the 4 KB sector first if using NOR Flash), and wait for the WIP/BUSY bit to clear.
  3. **Unplug USB / press Reset** and power back on.
- **Expected Output:** `saved_count` resumes from the exact pre-reset value instead of resetting to `0`.
- **Task:** Store a 4-byte `float` temperature threshold or string (`"STM32_OK"`) in SPI memory and verify it reads back intact after power-cycling.

---

## Key HAL APIs & Quick Checks

| Bus | API | Purpose |
| :--- | :--- | :--- |
| **I²C** | `HAL_I2C_IsDeviceReady` / `HAL_I2C_Mem_Read` / `HAL_I2C_Mem_Write` | Ping slaves and read/write internal registers |
| **SPI** | `HAL_SPI_TransmitReceive` / `HAL_SPI_Transmit` / `HAL_SPI_Receive` | Full-duplex synchronous data transfer |

- **Common Pitfalls:** Forgetting `addr << 1` on I²C · Missing `4.7 kΩ` I²C pull-ups · Forgetting `CS LOW → transfer → CS HIGH` or `WREN (0x06)` before writing SPI EEPROM/Flash.
- **Viva:** Why does I²C need pull-up resistors while SPI doesn't? · How does addressing scale with 4 slaves on I²C vs. SPI?
