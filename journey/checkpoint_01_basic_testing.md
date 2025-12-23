# Checkpoint 01 – Basic Hardware Validation

## Objective

Establish a reliable hardware foundation for the QT project by validating the Raspberry Pi Zero W setup and confirming basic electrical and GPIO functionality before introducing any complex behavior.

This checkpoint focused on making sure the system could be powered, accessed, and controlled consistently without instability.

---

## Scope

Raspberry Pi Zero W boot and operating system setup  
Power supply verification under idle conditions  
Basic GPIO access and control testing  
Environment setup for further development

---

## Activities Performed

The Raspberry Pi Zero W was flashed with a minimal operating system (Raspian OS) and configured for headless access. Network connectivity was verified to ensure reliable remote development and monitoring.

GPIO pins were tested individually using simple control scripts to confirm correct pin numbering, direction control, and signal reliability. Special attention was given to avoiding early pin conflicts that could affect future expansion.

Basic power behavior was observed during idle operation to ensure the system could run continuously without unexpected resets or voltage related issues.

---

## Validation Criteria

The Raspberry Pi boots consistently without errors  
Remote access remains stable over time  
GPIO pins respond correctly to control commands  
No unexpected restarts or power drops during idle operation

---

## Outcome

The Raspberry Pi Zero W was confirmed to be stable and ready for further development. GPIO access behaved as expected and the system showed no signs of instability during extended idle testing.

This checkpoint provided confidence that the base platform was reliable enough to begin integrating external hardware modules.

---

## Key Learnings

A stable power source is critical even before motors or sensors are connected  
Verifying GPIO behavior early prevents major refactoring later  
Establishing a clean development environment saves significant time in later stages
