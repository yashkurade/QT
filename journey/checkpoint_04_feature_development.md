# Checkpoint 04 – Feature Development and State Management

## Objective

Develop higher level behaviors and organize software into structured states to allow QT to exhibit consistent and meaningful interactions.  
Introduce office-appropriate features such as activity monitoring and timed responses to mimic real desk usage.

---

## Features Implemented

- Mapping touch inputs to specific motion sequences  
- Using distance sensor readings to trigger context-dependent responses  
- Incorporating orientation data from the MPU to adjust expressions and motion  
- Simple state machine to manage idle, active, interaction, and away states  
- Coordinating OLED feedback with current motion and state  
- Timer feature to track periods of user inactivity  
- Away detection that changes device behavior when the user is absent  

---

## Activities Performed

- Defined clear system states including idle, active, interaction, and away  
- Implemented motion sequences corresponding to touch, orientation, and proximity inputs  
- Integrated timer to measure user inactivity and trigger 'away' state after predefined period  
- Adjusted OLED display to show visual cues such as idle countdown or away notification  
- Tested state transitions under realistic office desk conditions to ensure smooth behavior  
- Ensured that adding timer and away detection did not conflict with existing motion and interaction logic  

---

## Validation Criteria

- Touch, proximity, and orientation inputs correctly update the current system state  
- Timer accurately tracks user inactivity and triggers away state reliably  
- Motion and visual feedback correspond to both active and away states without conflicts  
- Transitions between states, including automatic away mode, are smooth and predictable  
- No unexpected resets or mechanical errors occur during normal office desk use  

---

## Outcome

QT became a more realistic office desk companion capable of responding to both user interaction and periods of inactivity.  
The timer and away features added context-aware behavior, making the device feel attentive and dynamic on a desk.

---

## Key Learnings

- Adding time-based state transitions requires careful synchronization with other inputs  
- Away mode improves user experience and demonstrates practical application of sensors  
- Combining multiple inputs (touch, distance, orientation) with timers necessitates structured state management
