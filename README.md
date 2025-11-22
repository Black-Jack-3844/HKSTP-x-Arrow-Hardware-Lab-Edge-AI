# HKSTP x Arrow Hardware Lab - Edge AI

[![Project Status](https://img.shields.io/badge/status-active-brightgreen.svg)](https://github.com/Black-Jack-3844/HKSTP-x-Arrow-Hardware-Lab-Edge-AI)
[![License](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)

## 📖 Project Overview
This project focuses on practical Edge AI hardware development and optimization, aiming to turn Edge AI concepts into tangible solutions by standardizing workflows and lowering technical barriers. It centers on integrating the ST VL53L5CX Time-of-Flight (ToF) sensor with cross-platform embedded systems—NXP FRDM-IMX93 (Arm64) and Raspberry Pi 3—covering full-lifecycle development from environment setup to application testing.

The VL53L5CX is a state-of-the-art ToF sensor featuring a SPAD array, diffractive optics (DOE), and robust performance across ambient lighting conditions. It supports 16-zone multi-target ranging, up to 1MHz I2C communication, and flexible operation modes, making it ideal for smart sensing, industrial IoT, and low-power Edge applications.

## 🎯 Core Objectives
- Simplify Edge AI Hardware Development: Provide step-by-step guides and standardized workflows to overcome technical hurdles (cross-platform adaptation, sensor integration, kernel customization) without heavy upfront investment.
- Enable Cross-Platform Prototyping: Support both FRDM-IMX93 and Raspberry Pi 3, allowing developers to adapt solutions to diverse embedded Linux environments.
- Empower Advanced Sensor Applications: Unlock VL53L5CX’s full potential (multi-target tracking, I2C address customization, low-power sensing) via detailed driver integration and test frameworks.
- Deliver Reusable Technical Assets: Create a toolkit of driver configurations, device tree templates, and troubleshooting guides for broader community adoption.

## 🔧 Key Project Components
### 3.1 Hardware & Software Support
#### Hardware
- Core Platforms: NXP FRDM-IMX93 (high-performance low-power Arm64), Raspberry Pi 3 (broadly adopted embedded platform).
- Sensor: ST VL53L5CX ToF sensor (16-zone ranging, SPAD array, default I2C address 0x52, configurable via software).
- Peripherals: 6+ DuPont wires, TF cards (boot/deployment), pull-up resistors (I2C line stability), GPIO expansion (interrupt support).

#### Software
- Kernel & Tools: Linux 6.6.36 kernel, fsl-imx-xwayland 6.6-scarthgap SDK (FRDM-IMX93), Raspberry Pi Kernel source headers, GCC compiler, `make`/`dd`/`zstdcat` (build/flashing).
- Driver: VL53L5CX Linux Driver v2.0.0 (based on Ultra Lite Driver/ULD, supports User Space and Full Kernel modes).
- Debug Tools: MobaXterm (serial communication), I2C utility tools, `dmesg` (kernel logging).

#### Standardized Workflows
- System flashing (TF card-based), cross-platform environment configuration, kernel compilation, driver porting, hardware wiring, multi-sensor I2C address setup, application testing.

### 3.2 Driver Architecture & Modes
The VL53L5CX Linux Driver package includes modular components for flexible development:
- `kernel`/`user`: Dual operation modes (toggled via `STMVL53L5CX_KERNEL` compilation flag) – User Space (simplified development) and Full Kernel (optimized performance).
- `examples`: 11+ test cases (basic ranging, multi-target detection, motion indicator, xtalk calibration, power mode management).
- `platform`: Mandatory macros/functions (configurable for cross-platform adaptation).
- `test`: Menu-driven application interface for rapid feature validation.
- `uld-driver`: Core VL53L5CX ULD (refer to ST UM2284 for detailed specs).

### 3.3 Technical Highlights
- Cross-Platform Adaptation: Validated workflows for FRDM-IMX93 and Raspberry Pi 3, with reusable device tree templates and driver configurations.
- Advanced Sensor Control: Support for VL53L5CX’s 16-zone data output, I2C address customization (via `vl53l5cx_set_i2c_address()`), and low-power mode (LPn pin control).
- Dual Driver Modes: Switch between User Space (fast prototyping) and Full Kernel (production-grade performance) via a single compilation flag.
- Interrupt-Driven Testing: Guides for implementing GPIO callbacks for interrupt-dependent examples (detection thresholds, motion indicator).

## 🚀 End-to-End Development Process
### Phase 1: Environment Setup
- **FRDM-IMX93**: Mount TF card via `lsblk -a`, copy kernel source/SDK, install SDK, and configure environment with:
  ```bash
  source /opt/fsl-imx-xwayland/6.6-scarthgap/environment-setup-armv8a-poky-linux
  ```
- **Raspberry Pi 3**: Install matching kernel source headers, enable I2C via `raspi-config` or `/boot/config.txt` (add):
  ```bash
  dtparam=i2c_arm=on
  dtparam=i2c1_baudrate=1000000
  ```
- **Common Fixes**:
  - Resolve `LD_LIBRARY_PATH` conflicts: `unset LD_LIBRARY_PATH`
  - Install missing `ncurses5-dev`: `sudo apt-get install libncurses5-dev`

### Phase 2: Hardware Connection
#### FRDM-IMX93 ↔ VL53L5CX
| Sensor Pin | FRDM-IMX93 Pin | Description |
|------------|----------------|-------------|
| GND        | P11 39         | Ground      |
| PWR_EN     | P12 1          | Power Enable |
| AVDD       | P11 17         | Analog Power (3.3V) |
| IOVDD      | P11 3          | I/O Power (3.3V) |
| SDA        | P11 5          | I2C4 SDA    |
| SCL        | I2C4 SCL       | I2C4 Clock  |
- Configure pin control in `imx93-11x11-frdm.dts` (`pinctrl_lpi2c4` for I2C, `pinctrl_st_irq` for interrupts).

#### Raspberry Pi 3 ↔ VL53L5CX
| Sensor Pin | RPi 3 Pin      | Description |
|------------|----------------|-------------|
| AVDD/IOVDD | 3.3V (Pin 1)   | Power (3.3V) |
| GND        | GND (Pin 6)    | Ground      |
| SDA        | GPIO2 (Pin 3)  | I2C SDA     |
| SCL        | GPIO3 (Pin 5)  | I2C SCL     |
| PWR_EN     | GPIO4 (Pin 7)  | Power Enable |
| INT        | GPIO17 (Pin 11)| Interrupt   |
- Add pull-up resistors on I2C lines for stable communication.

### Phase 3: Kernel & Driver Setup
#### Kernel Compilation
- **FRDM-IMX93**:
  ```bash
  make imx_v8_defconfig
  make menuconfig  # Enable VL53L5CX driver (Device Drivers → Misc devices)
  make -j16
  ```
- **Raspberry Pi 3**:
  ```bash
  make dtb  # Compile device tree blob
  echo "dtoverlay=stmvl53l5cx" >> /boot/config.txt  # Add overlay
  make -C /lib/modules/$(uname -r)/build M=$(pwd)/kernel modules  # Compile kernel module
  ```

#### Driver Integration
- Extract VL53L5CX driver, create `st-tof-vl53` directory (FRDM-IMX93) or use pre-configured `platform` folder (Raspberry Pi 3).
- Toggle driver mode via `Makefile` (add `STMVL53L5CX_KERNEL` for Full Kernel mode).

#### Multi-Sensor Configuration
1. Pull down LPn pins of unused sensors, pull up target sensor’s LPn.
2. Run `vl53l5cx_set_i2c_address()` to set unique addresses (avoid conflicts).

### Phase 4: Application Compilation & Testing
1. **Compile**: Navigate to driver test directory and build:
   ```bash
   cd VL53L5CX_Linux_driver_2.0.0/user/test/
   make  # Integrates ULD API, examples, and platform code
   ```
2. **Test**: Execute the menu-driven application:
   ```bash
   ./menu
   ```
   Select test options:
   - 1: Basic ranging (16-zone distance data in mm)
   - 5: Multi-target per zone detection
   - 9/11: Interrupt-driven features (requires GPIO callback setup)
3. **Validate**: Check serial output for zone status (6 = valid, 255 = invalid) and distance measurements.

## 📝 Project Description
This project delivers cross-platform Edge AI hardware development, focusing on VL53L5CX ToF sensor integration with FRDM-IMX93 and Raspberry Pi 3. It standardizes workflows for environment setup, kernel compilation, driver porting (dual modes), and application testing, addressing pain points like I2C conflicts and cross-platform adaptation. The result is a functional prototype enabling 16-zone multi-target ranging, with reusable tools for broader embedded sensing applications.

## 📈 Project Outcomes
- **Functional Prototype**: A cross-platform Edge AI device with 16-zone precision ranging, multi-target tracking, and low-power operation.
- **Reusable Assets**: Device tree templates, driver configurations, and step-by-step guides for FRDM-IMX93/Raspberry Pi 3.
- **Technical Capabilities**: Proven expertise in embedded Linux kernel customization, sensor driver porting, and cross-platform hardware-software integration.

## 📚 References
- ST VL53L5CX User Manual (UM2284)
- NXP FRDM-IMX93 Technical Reference Manual
- Raspberry Pi 3 I2C Configuration Guide
- VL53L5CX Linux Driver ULD Documentation

---

*Last updated: 2025-11-22*  
*Maintained by: Yuhang ZHOU
