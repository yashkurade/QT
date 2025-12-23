# Hardware Components

This document provides an overview of all hardware components used in the QT Desk Companion, along with their purpose and key specifications.

---

## Raspberry Pi Zero W

- **Role**: Main controller for all sensors, actuators, and display  
- **Purpose**: Processes inputs, drives outputs, and coordinates system behavior  
- **Key Features**:  
  - 1 GHz single-core CPU  
  - 512 MB RAM  
  - GPIO pins for sensor and actuator connections  
  - I2C and PWM support for communication and motion control  
- **Usage in QT**: Controls servos, reads sensor data, updates OLED display, manages timer and away logic

---

## SG90 Servo Motors

- **Role**: Actuators for motion  
- **Purpose**: Provide controlled physical movement to make the device expressive  
- **Key Features**:  
  - 180-degree rotation range  
  - PWM controlled  
  - Compact and lightweight  
- **Usage in QT**: Executes motion sequences for idle, active, interaction, and away states

---

## TTP223 Capacitive Touch Sensors

- **Role**: User input detection  
- **Purpose**: Capture touch interactions for direct device response  
- **Key Features**:  
  - Capacitive touch sensing  
  - Low power consumption  
  - Simple digital output (high/low)  
- **Usage in QT**: Maps touch events to motion and display feedback

---

## VL53L0X Distance Sensor

- **Role**: Proximity sensing  
- **Purpose**: Detects objects or users near the device  
- **Key Features**:  
  - Time-of-Flight (ToF) sensor  
  - Measures distance accurately up to ~2 meters  
  - I2C interface  
- **Usage in QT**: Triggers context-aware responses and supports idle/away detection

---

## MPU-Based IMU

- **Role**: Orientation detection  
- **Purpose**: Monitors tilt and movement of the device  
- **Key Features**:  
  - 3-axis accelerometer  
  - 3-axis gyroscope  
  - I2C communication  
- **Usage in QT**: Adjusts motion and OLED expressions based on device orientation

---

## OLED Display

- **Role**: Visual feedback  
- **Purpose**: Displays expressions, states, and activity indicators  
- **Key Features**:  
  - Small form factor (0.96")  
  - I2C interface  
  - High contrast for clear visibility  
- **Usage in QT**: Shows device state, idle timers, and simple expression graphics

---

## Summary

Each component was chosen for **compactness, low power consumption, and compatibility** with Raspberry Pi Zero W.  
The integration of these components allows QT to provide responsive, interactive, and context-aware behavior while remaining modular and scalable for future enhancements.
