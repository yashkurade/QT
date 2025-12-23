# State Machine Design

The QT Desk Companion uses a state machine to manage system behavior in a predictable and structured manner.  
This approach ensures that inputs from sensors, timers, and orientation data result in consistent motion and display output.

---

## Purpose of the State Machine

- Coordinate multiple inputs without conflict  
- Define clear behavior boundaries  
- Simplify feature expansion and debugging  
- Maintain predictable transitions between behaviors  

---

## Core States

### Idle State

The default state when the device is powered on and no interaction is detected.

Behavior:
- Minimal or subtle motion
- Neutral display output
- Continuous monitoring of sensors

Entry Conditions:
- System startup
- Completion of an interaction
- No activity detected within a defined time window

---

### Active State

Triggered when user presence is detected but no direct interaction occurs.

Behavior:
- Light motion indicating awareness
- Display shows active or attentive indicators
- Prepares system for interaction

Entry Conditions:
- Proximity detected via distance sensor
- Orientation change indicating handling or movement

---

### Interaction State

Engaged when the user directly interacts with the device.

Behavior:
- Defined motion sequences
- Immediate display feedback
- High responsiveness to touch input

Entry Conditions:
- Touch sensor activation
- Combination of proximity and orientation triggers

---

### Away State

Represents periods of inactivity or absence.

Behavior:
- Motion reduced or disabled
- Display shows low-power or resting indication
- System remains alert for wake-up triggers

Entry Conditions:
- Inactivity timer exceeds defined threshold
- No proximity or touch input for extended duration

---

## State Transitions

- Idle → Active: User presence detected  
- Active → Interaction: Touch input detected  
- Interaction → Idle: Interaction completes  
- Any State → Away: Inactivity timer expires  
- Away → Active: Proximity or orientation change detected  

Transitions are governed by sensor input, timers, and orientation data to avoid abrupt or conflicting behavior.

---

## Timer Integration

Timers play a critical role in state transitions.

Responsibilities:
- Track user inactivity duration
- Control transition into Away state
- Prevent rapid or accidental state switching

Timers are reset upon valid interaction or presence detection.

---

## Orientation-Based Influence

Orientation data influences behavior within states rather than creating separate states.

Examples:
- Tilt angle modifies motion intensity
- Sudden movement can interrupt Away state
- Orientation changes refine interaction response

---

## Benefits of This Design

- Predictable system behavior  
- Reduced complexity when adding new features  
- Clear separation between sensing and actuation  
- Easier debugging and testing  

---

## Summary

The state machine acts as the central decision-making mechanism for QT.  
By clearly defining states
