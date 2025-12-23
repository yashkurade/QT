# Checkpoint 02 – Hardware Integration

## Objective

Integrate all primary hardware components with the Raspberry Pi Zero W and verify that they can operate together without electrical, timing, or communication conflicts.

This checkpoint focused on moving from isolated hardware validation to a connected system while maintaining stability.

---

## Hardware Integrated

- SG90 servo motors  
- TTP223 capacitive touch sensors  
- VL53L0X distance sensor  
- MPU based IMU for orientation detection  
- OLED display  

---

## Activities Performed

- Planned and finalized GPIO pin mapping to avoid overlaps and future conflicts  
- Connected servo motors and verified PWM signal stability  
- Integrated touch sensors and tested responsiveness across multiple presses  
- Established I2C communication for the distance sensor, IMU, and OLED display  
- Verified that multiple I2C devices could coexist on the same bus  

During integration, each component was enabled one at a time to isolate issues and reduce debugging complexity.

---

## Challenges Encountered

- Servo motors introduced noise that affected overall system stability  
- Initial I2C timing issues were observed when multiple devices were active  
- Power fluctuations occurred during rapid servo movement  

---

## Mitigation and Adjustments

- Revised power routing and grounding strategy  
- Adjusted servo control timing to reduce interference  
- Verified I2C addressing and communication order  

These changes significantly improved overall system stability.

---

## Validation Criteria

- All sensors respond consistently when active together  
- Servo motion remains stable during extended operation  
- OLED display updates correctly without flicker or freezes  
- No I2C communication errors during normal use  

---

## Outcome

All major hardware components were successfully integrated and operated reliably as a single system. The platform was now capable of supporting higher level behavior and interaction logic.

This checkpoint marked the transition from hardware setup to functional system development.

---

## Key Learnings

- Power management becomes critical as soon as motors are introduced  
- Incremental integration reduces debugging time significantly  
- Early pin planning prevents architectural limitations later
