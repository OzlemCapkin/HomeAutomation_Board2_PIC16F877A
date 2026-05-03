# Home Automation System - Peripheral Control Unit (Board 2)

This repository contains the Assembly source code for **Board 2** of a PIC16F877A-based Home Automation System. This unit is responsible for handling advanced sensors (I2C) and controlling mechanical actuators.

## 🚀 Features

- **BMP180 Sensor Integration**: I2C-based communication logic (`bmp180_i2c.asm`) for high-precision pressure and altitude sensing.
- **Actuator Control**: Dedicated logic for controlling curtains or blinds (`perde_board2.asm`) using motor drivers.
- **LCD Interface**: Character LCD control for localized data visualization.
- **Serial Communication**: UART-based data synchronization (`uart_board2.asm`) with Board 1.
- **Optimized Assembly**: Low-level peripheral control for maximum performance.

## 🛠️ Hardware Requirements

- **Microcontroller**: Microchip PIC16F877A
- **Sensor**: BMP180 (Barometric Pressure/Temperature via I2C)
- **Actuators**: DC Motor or Stepper Motor for curtain control
- **Display**: 16x2 Character LCD
- **Clock**: External Crystal

## 📂 Project Structure

- `main_board2.asm`: Main loop and system orchestration.
- `bmp180_i2c.asm`: I2C protocol implementation for the BMP180 sensor.
- `perde_board2.asm`: Logic for automated/manual curtain movement.
- `lcd_control.asm`: Low-level LCD driver routines.
- `uart_board2.asm`: Serial link for board-to-board communication.
- `Config/`: Peripheral configuration and bit settings.

## 🔧 Installation & Compilation

1. Clone the repository:
   ```bash
   git clone https://github.com/OzlemCapkin/HomeAutomation_Board2_PIC16F877A.git
   ```
2. Open the project in **MPLAB X IDE**.
3. Use the **MPASM** assembler to compile the `.asm` files.
4. Flash the resulting `.hex` file to the PIC16F877A using a programmer like **PICkit 3**.

## 📄 License

This project is licensed under the MIT License.
