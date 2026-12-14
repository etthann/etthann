# Ethan Ieong

Computer Engineering student at Toronto Metropolitan University (graduating April 2028). I write firmware, design PCBs and build robot software. Looking for embedded, firmware and hardware internships for Summer 2027.

[Website](https://ethanieong.dev/) · [LinkedIn](https://www.linkedin.com/in/ethan-ieong) · [Email](mailto:ethanieong99@gmail.com)

## Now

**Firmware Developer Intern, The Home Depot Canada** (Sept 2026 to April 2027)
- STM32L031 power-management module that wakes a Raspberry Pi for scheduled shelf captures, sized for a 2-year battery life across 500+ units
- 2-layer KiCad board with a synchronous buck, ideal-diode back-feed blocking and reverse-polarity protection, at about 3.6 µA quiescent current
- C firmware: RTC wake from Stop mode, boot/shutdown state machine with a fail-safe, I2C link to the Pi, ADC current monitoring

## Work

**Control Systems Software Lead, MetRocketry** · [Canards-Software](https://github.com/Ryerson-Rocketry/Canards-Software)
- Roll-stabilizing canards on an STM32 with FreeRTOS, 221 µs actuator latency
- Quaternion EKF (attitude) and linear Kalman filter (altitude, velocity) on a Cortex-M4, 119 µs and 6.5 µs updates
- SPI/I2C sensor drivers at 50 Hz, paced by interrupts and binary semaphores instead of polling

**Flight Computer PCB** · [Canards-PCB](https://github.com/Ryerson-Rocketry/Canards-PCB)
- 4-layer KiCad board with power and ground planes and 50 Ω RF traces; IMU, GPS and barometer over SPI and I2C
- LoRa downlink telemetry up to 45k ft
- 4-bit SDIO bus length-matched within 2.5 mm

**Research Assistant, ISRMM Lab** (Unitree G1 humanoid)
- C++ control stack with an FSM and a polymorphic behavior interface over Unitree SDK2
- YOLOv8 detections deprojected to 3D and moved into the robot base frame through the ROS2 TF tree, giving grasp poses for MoveIt2
- Isaac Sim + Omniverse Replicator pipeline that generated 2,000+ labelled training images

**First Insurance Funding (FIFC)**
- Full Stack Developer Intern (Summer 2025)
- IT Support Intern (Summer 2024)

## Tools

- **Languages:** C, C++, Python
- **Embedded:** STM32, Arm Cortex-M, FreeRTOS, I2C, SPI, UART, CMake, GDB
- **Hardware:** KiCad, Logic Analyzers, Oscilloscope
- **Robotics:** ROS2, MoveIt2, RViz2, Isaac Sim, Jetson Orin, OpenCV, YOLOv8
- **Other:** Linux, Git, Docker
