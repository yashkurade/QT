# Software Architecture

The QT Desk Companion software is designed with a modular and state-driven architecture to manage multiple sensors, actuators, and display components in a reliable and scalable way.

The architecture emphasizes clarity, separation of responsibilities, and ease of future expansion.

---

## Architectural Overview

The software is structured into independent modules that communicate through a central state machine.  
Each module handles a specific responsibility, reducing coupling and simplifying debugging.

Core architectural layers include:

- Hardware abstraction layer  
- Behavior and motion control  
- State management  
- Application logic and scheduling  

---

## Modular Design

### Hardware Abstraction Layer

This layer isolates direct hardware access from the rest of the system.

Responsibilities:
- Reading sensor data (touch, distance, orientation)
- Driving actuators (servo motors)
- Updating the OLED display
- Managing GPIO and I2C communication (including bit-banged I2C)

This separation allows hardware changes without affecting higher-level logic.

---

### State Machine

The state machine is the core of the system.

Primary states include:
- Idle
- Active
- Interaction
- Away

Responsibilities:
- Handle transitions based on sensor input and timers
- Ensure predictable behavior
- Prevent conflicting actions between motion and display updates

Each state defines allowed actions and responses.

---

### Motion and Behavior Controller

This module translates high-level states into physical motion.

Responsibilities:
- Servo angle control and motion limits
- Motion smoothing and timing
- State-specific movement patterns

Motion logic is isolated to prevent interference with sensor processing.

---

### Sensor Processing

Sensor inputs are processed independently before influencing system behavior.

Responsibilities:
- Debouncing touch inputs
- Filtering distance sensor readings
- Interpreting IMU orientation data

Processed data is passed to the state machine rather than directly controlling outputs.

---

### Display Management

The display module handles all OLED-related updates.

Responsibilities:
- Rendering expressions and indicators
- Displaying timer and away status
- Synchronizing visuals with system state

This ensures visual feedback remains consistent across states.

---

### Scheduling and Timing

Timing logic is centralized to avoid blocking behavior.

Responsibilities:
- Tracking inactivity duration
- Managing timer-based features
- Coordinating periodic updates without affecting responsiveness

---

## Communication Flow

1. Sensors capture raw input  
2. Sensor processing filters and interprets data  
3. State machine evaluates inputs and timers  
4. Motion and display controllers execute state-specific behavior  

This flow ensures consistent and predictable system operation.

---

## Scalability and Maintainability

- New sensors can be added by extending the hardware abstraction layer  
- New behaviors can be introduced by adding states or transitions  
- Clear module boundaries simplify testing and debugging  

---

## Summary

The QT software architecture balances simplicity and flexibility.  
By separating hardware control, state management, and behavior logic, the system remains stable while supporting future enhancements and feature expansion.
