# Hardware Wiring and Pin Mapping

This document describes the wiring and GPIO mapping for the QT Desk Companion using the Raspberry Pi Zero W.  
All connections are designed to ensure proper operation of sensors, actuators, and display while maintaining system stability.

---

## Servo Motors (SG90)

| Servo | GPIO Pin | Power | Ground | Notes |
|-------|----------|-------|--------|-------|
| Servo 1 | GPIO 20 | 5V | GND | Controls motion along primary axis |
| Servo 2 | GPIO 21 | 5V | GND | Controls secondary motion axis |

> PWM signals are generated from the Raspberry Pi GPIO pins. Ensure external power is sufficient if multiple servos move simultaneously.

---

## Touch Sensors (TTP223)

| Sensor | GPIO Pin | Power | Ground | Notes |
|--------|----------|-------|--------|-------|
| Touch 1 | GPIO 25 | 3.3V | GND | Maps to first interaction input |
| Touch 2 | GPIO 8  | 3.3V | GND | Maps to second interaction input |
| Touch 3 | GPIO 7  | 3.3V | GND | Maps to third interaction input |

> Sensors output digital HIGH/LOW signals to the GPIO pins. Software includes debouncing to prevent false triggers.

---

## Distance Sensor (VL53L0X)

| Component | GPIO Pin | Power | Ground | Notes |
|-----------|----------|-------|--------|-------|
| VL53L0X | SDA: GPIO 24 | 3.3V | GND | Bit-banged I2C SDA |
|          | SCL: GPIO 23 |       |        | Bit-banged I2C SCL |

> Distance readings are used for proximity detection and inactivity timers.

---

## Orientation Sensor (MPU IMU)

| Component | GPIO Pin | Power | Ground | Notes |
|-----------|----------|-------|--------|-------|
| MPU-6050 | SDA: GPIO 24 | 3.3V | GND | Shares I2C bus with VL53L0X if addresses are different |
|          | SCL: GPIO 23 |       |        | Provides tilt and motion data for orientation-based behavior |

---

## OLED Display

| Component | GPIO Pin | Power | Ground | Notes |
|-----------|----------|-------|--------|-------|
| OLED Display | SDA: GPIO 24 | 3.3V | GND | Shared I2C bus with sensors |
|             | SCL: GPIO 23 |       |        | Displays device state, expressions, and timers |

---

## Power Considerations

- Servos require 5V power; connect directly to a stable 5V source capable of handling combined current.  
- Sensors and OLED require 3.3V; ensure proper voltage regulation.  
- Connect all grounds together to avoid floating voltage issues.  

---

## Notes

- Maintain separate power lines for high-current devices (servos) and low-current sensors for stability.  
- Bit-banged I2C is used for VL53L0X; software ensures correct timing to prevent conflicts.  
- Pin assignments can be adjusted if additional sensors or actuators are added, provided no conflicts occur on the I2C bus or GPIO lines.
