# ROSArduinoBridge

## Overview

The ROSArduinoBridge is a project that enables communication between ROS (Robot Operating System) and Arduino boards. This bridge allows you to interface ROS with various hardware components such as motors and encoders using an Arduino.

## Requirements

- **Arduino Board:** Arduino UNO R3 or Arduino Nano is recommended.
- **Arduino IDE:** Ensure you have the Arduino IDE installed.
- **ROS (Robot Operating System):** Compatible with ROS Noetic or ROS 2.

## Installation

1. **Download the Code:**
   - Clone or download the repository from [GitHub](https://github.com/reaper1947/ros_arduino_bridge).

2. **Configure the Encoder and Motor Pins:**
   - Open `encoder_driver.h` and configure the encoder pin settings.
   - Open `motor_driver.h` and configure the motor pin settings.

3. **Upload the Code to Your Arduino:**
   - Open `ROSArduinoBridge.ino` in the Arduino IDE.
   - Select the appropriate board (Arduino UNO R3 or Arduino Nano) from the Tools menu.
   - Connect your Arduino to your computer using a USB cable.
   - Click on the Upload button to upload the code to the Arduino.

4. **Connect Your Hardware:**
   - Wire your motor, encoder, and MCU (Microcontroller Unit) to the appropriate pins as specified in `encoder_driver.h` and `motor_driver.h`.

## Wiring Instructions

- **Encoder Pins:** Connect the encoder pins as defined in `encoder_driver.h`.
- **Motor Pins:** Connect the motor pins as defined in `motor_driver.h`.
- **MCU Connections:** Ensure all connections are secure and correct according to your specific setup.

## Troubleshooting

- Ensure all hardware connections are properly made.
- Double-check the pin configurations in `encoder_driver.h` and `motor_driver.h`.
- Make sure the Arduino IDE is properly set up and your board is correctly selected.

## Support

For additional support or questions, please refer to the [issues section](https://github.com/reaper1947/ros_arduino_bridge/issues) of the GitHub repository or contact the repository maintainer.
