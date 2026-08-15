# MPU-6050 Sensor Driver for STM32

A custom C driver implementation for interfacing the **MPU-6050 6-axis Accelerometer and Gyroscope** sensor with an STM32 microcontroller (built and tested using the **NUCLEO-F446RE** development board and STM32CubeIDE).

---

## 🚀 Features
* **I2C Communication:** Efficient register reads and writes using STM32 HAL I2C APIs.
* **Sensor Initialization & Configuration:** Wakes up the MPU-6050, configures the sample rate, clock source, and sets full-scale ranges for both the accelerometer and gyroscope.
* **Raw Data Access:** Reads raw 16-bit values for accelerometer ($X, Y, Z$), gyroscope ($X, Y, Z$), and temperature.
* **Demonstration Files:** Includes demo media (`LIVEvalues.mp4`, `sensor+stm32.mp4`) showing real-time sensor output.

---

## 🛠️ Hardware & Pinout Connections

| MPU-6050 Pin | STM32F446RE Pin | Description |
| :--- | :--- | :--- |
| **VCC** | 3.3V | Power Supply |
| **GND** | GND | Ground |
| **SCL** | PB8 (or appropriate I2C1 SCL) | I2C Clock |
| **SDA** | PB9 (or appropriate I2C1 SDA) | I2C Data |

---

## 📂 Repository Structure

```text
📦 MPU-6050-Sensor-Driver
 ┣ 📂 Core               # Application source and header files
 ┣ 📂 Drivers            # STM32 HAL and CMSIS drivers
 ┣ 📂 EWARM              # IAR workspace files
 ┣ 📜 MPU6050 SENSOR DRIVER.ioc # STM32CubeMX project file
 ┣ 📜 STM32F446RETX_FLASH.ld    # Linker script
 ┣ 🎥 LIVEvalues.mp4     # Demo recording of live sensor values
 ┗ 🎥 sensor+stm32.mp4   # Hardware setup and demonstration video
