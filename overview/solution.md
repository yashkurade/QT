# Solution

QT addresses the problem of creating an interactive, context-aware desk companion through a combination of hardware integration, software architecture, and iterative development.

---

## Hardware Solution

- **Raspberry Pi Zero W**: Acts as the main controller for sensors, actuators, and display.  
- **SG90 Servo Motors**: Provide motion responses that are safe, smooth, and expressive.  
- **TTP223 Capacitive Touch Sensors**: Capture user input for direct interaction.  
- **VL53L0X Distance Sensor**: Detects user presence or proximity to trigger context-aware responses.  
- **MPU-Based IMU**: Monitors orientation and tilt to adjust motion and visual feedback.  
- **OLED Display**: Provides clear, real-time visual feedback based on system state.

---

## Software Solution

- **Modular Software Architecture**: Separates hardware abstraction, motion control, sensor input, and state management for maintainability and future expansion.  
- **State Machine Design**: Manages idle, active, interaction, and away states, ensuring predictable and coordinated behavior.  
- **Timer and Away Detection**: Tracks user inactivity and adjusts motion and display output accordingly.  
- **Integration of Inputs**: Touch, distance, and orientation inputs combined to drive motion and display feedback coherently.  
- **OTA Firmware Update Mechanism**: Enables easy updates without physical access to the device.

---

## Development Approach

- **Checkpoint-Based Iterative Development**: Project progressed through seven structured checkpoints, each focusing on validation, integration, feature addition, optimization, and scalability.  
- **Incremental Testing**: Hardware modules were tested individually before full integration to reduce debugging complexity.  
- **Realistic Interaction Simulation**: Timer and away features were tested under typical office desk conditions to ensure practical usability.

---

## Outcome

The solution resulted in a fully functional, interactive desk companion capable of responding to touch, proximity, and orientation while providing visual feedback through motion and display.  
The system is stable, modular, and scalable, forming a solid foundation for future enhancements or productization.

---

## Key Takeaways

- Combining hardware and software in a structured, checkpoint-based workflow reduces errors and improves maintainability.  
- Modular design and state machine implementation allow smooth integration of new features.  
- Context-aware interactions enhance usability and make the device feel responsive and “alive” in a real-world environment.
