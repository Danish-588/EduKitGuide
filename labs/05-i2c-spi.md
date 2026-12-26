# Lab 05 — I²C & SPI: Synchronous Chip-to-Chip Buses *(Optional / Combined)*

**Goal:** Compare STM32's two core synchronous serial buses side-by-side in one lab: **I²C** (2-wire addressed bus for sensors) and **SPI** (4-wire high-speed full-duplex bus for flash/EEPROM/displays).

---

## Hardware Block

- **I²C (`I2C1`, `PB6`/`PB7` or `PB8`/`PB9`):** Any 3.3 V I²C sensor — e.g., **MPU6050 IMU** (`0x68`), **LM75/TMP102** temp sensor (`0x48`), or **AT24Cxx** EEPROM (`0x50`) — with pull-up resistors (`4.7 kΩ` to `3.3 V`)
- **SPI (`SPI1`):** Any 3.3 V SPI chip — e.g., **W25Qxx** SPI Flash, **25AA160** SPI EEPROM, or an SPI IMU — plus a dedicated `GPIO_Output` pin for Chip Select (`SPI_CS`, idle `HIGH`)

---

## STM32CubeIDE (`.ioc`) Setup

1. **Connectivity → I2C1:**
   - Mode: `I2C`
   - `I2C Speed Mode`: `Standard Mode` (`100000 Hz`), `7-bit` addressing
2. **Connectivity → SPI1:**
   - Mode: `Full-Duplex Master`, `Hardware NSS Signal`: `Disable`
   - `Data Size`: `8 Bits`, `First Bit`: `MSB First`, `Prescaler`: `16` (~5 MHz safe starting clock)
   - `CPOL = Low`, `CPHA = 1 Edge` (SPI Mode 0 — check your slave datasheet)
   - Pick a free pin as `GPIO_Output` named `SPI_CS` with initial output level **`HIGH`**.

---

## Key HAL APIs

| Bus | Function | Purpose |
| :--- | :--- | :--- |
| **I²C** | `HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, 2, 10)` | Pings a 7-bit address (great for building a bus scanner) |
| **I²C** | `HAL_I2C_Mem_Read(&hi2c1, addr << 1, reg, I2C_MEMADD_SIZE_8BIT, buf, len, 100)` | Reads `len` bytes starting from internal register `reg` |
| **I²C** | `HAL_I2C_Mem_Write(...)` | Writes config/data bytes to an internal register |
| **SPI** | `HAL_SPI_TransmitReceive(&hspi1, tx, rx, len, 100)` | Clocks out `tx` while simultaneously reading `rx` |

> **#1 STM32 I²C Gotcha:** STM32 HAL expects the 7-bit I²C address **left-shifted by 1** (`0x68 << 1`). Passing raw `0x68` is the single most common reason I²C returns `HAL_ERROR` (NACK).

---

## Minimal Reference Code

### Part A — I²C Bus Scanner + Sensor Register Read (e.g., MPU6050)

```c
/* 1. Scan all 7-bit I2C addresses (0x08..0x77) and print found devices over USART2 */
for (uint8_t addr = 0x08; addr <= 0x77; addr++) {
    if (HAL_I2C_IsDeviceReady(&hi2c1, (uint16_t)(addr << 1), 2, 10) == HAL_OK) {
        char msg[32];
        int n = snprintf(msg, sizeof(msg), "I2C device at 0x%02X\r\n", addr);
        HAL_UART_Transmit(&huart2, (uint8_t *)msg, n, 50);
    }
}

/* 2. Read a device ID register (example: MPU6050 WHO_AM_I = reg 0x75 -> returns 0x68) */
uint8_t who_am_i = 0;
HAL_I2C_Mem_Read(&hi2c1, (0x68 << 1), 0x75, I2C_MEMADD_SIZE_8BIT, &who_am_i, 1, 100);
```

### Part B — SPI Transaction with Manual Chip Select (e.g., W25Qxx JEDEC ID)

```c
/* Read 3-byte JEDEC ID from SPI Flash using command 0x9F */
uint8_t tx[4] = { 0x9F, 0x00, 0x00, 0x00 };
uint8_t rx[4] = { 0 };

HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_RESET); // Select slave (CS LOW)
HAL_SPI_TransmitReceive(&hspi1, tx, rx, 4, 100);
HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);   // Release slave (CS HIGH)

/* rx[1]=Manufacturer ID (e.g. 0xEF for Winbond), rx[2]=Type, rx[3]=Capacity */
```

---

## Explore: See It → Try It → Change It

1. **See It:**
   - Run the I²C scanner and verify your sensor's hex address appears in the UART terminal.
   - Run the SPI ID read and confirm non-zero, non-`0xFF` bytes appear in **Live Expressions**.
2. **Try It (Real Data):**
   - **I²C:** Wake up the sensor (e.g., write `0x00` to MPU6050 `PWR_MGMT_1` `0x6B`) and read live acceleration/temperature registers into UART.
   - **SPI:** Write a button counter or calibration byte to SPI EEPROM/Flash, **power-cycle the kit**, and read it back on boot to verify non-volatile persistence.
3. **Change It:**
   - Put **two I²C devices** on the same `SDA`/`SCL` lines (e.g., sensor + OLED) and verify the scanner detects both addresses simultaneously.
   - Measure `SCL` (`100 kHz`) vs. `SCK` (`~5 MHz`) on a DSO/logic analyzer to see the speed difference firsthand.

---

## Pitfalls & Viva Checks

- **Pitfalls:**
  - Forgetting `addr << 1` in STM32 `HAL_I2C_*` calls.
  - Missing `4.7 kΩ` pull-ups on `SDA`/`SCL` (I²C lines are open-drain; without pull-ups they stay stuck LOW).
  - Reading `0x00` or `0xFF` on SPI usually means `CS` wasn't pulled LOW, `MISO`/`MOSI` are swapped, or `CPOL`/`CPHA` mode is wrong.
- **Viva Checks:**
  1. Why does I²C need pull-up resistors while SPI does not?
  2. How do you connect 4 slaves on I²C vs. 4 slaves on SPI?
  3. Why is SPI preferred over I²C for high-speed displays and flash memory?
