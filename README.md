# QT Desk Companion

QT is an interactive desk companion built using Raspberry Pi Zero W.  
The project focuses on hardware–software interaction, physical motion, and system level embedded design rather than only user interface or application logic.

This repository documents the design approach, architecture, and development process of the project.

---

## What QT Is

QT is a small physical device designed to sit on a desk and respond to its environment.  
It reacts to touch, proximity, and physical orientation, and expresses simple emotion like states using motion and visual feedback.

The goal of the project was not to build a novelty gadget, but to explore how embedded systems can be structured and developed as a complete product.

---

## Why This Project Was Built

The project was built to understand end to end embedded system development, starting from basic hardware testing and moving towards full system integration.

It was also intended to move beyond isolated experiments with sensors or motors and instead focus on how multiple hardware components interact under real constraints such as timing, power, and GPIO limitations.

Another key objective was to practice designing software architecture around hardware behavior rather than treating hardware as an afterthought.

---

## Core Capabilities

- Touch based user interaction using capacitive touch sensors

- Servo driven physical motion

- OLED based visual feedback

- Distance aware behavior using a time of flight sensor

- Orientation aware behavior using an IMU for motion and tilt detection

- Emotion like expressions driven by system state mapping rather than machine learning

- Modular and feature based software structure

- Support for an OTA firmware update workflow

---

## Hardware Overview

- Raspberry Pi Zero W

- SG90 servo motors

- TTP223 capacitive touch sensors

- VL53L0X distance sensor

- MPU based IMU for orientation detection

- OLED display

Detailed wiring, pin mapping, and power considerations are documented in the hardware section of this repository.

---

## Development Approach

QT was developed using a checkpoint based approach.  
Each stage focused on validating a specific part of the system before moving to the next level of complexity.

![QT Desk Companion](images/Development_Approach.png)

Development started with basic hardware and GPIO validation, followed by individual module testing. Motion control, sensor input, and display handling were then integrated step by step. Higher level behavior and features were added only after the system was stable.

Design decisions, challenges, and learnings from each stage are documented in the journey section of this repository.

---

## Repository Focus

This repository is intended as a project showcase and technical documentation.

It contains the problem statement, system architecture, hardware design, development roadmap, and lessons learned throughout the project lifecycle.

---

## Project Status

- Functional prototype completed

- Architecture and development process documented

- Designed with future expansion and refinement in mind

---

## Author

It's me lol...
