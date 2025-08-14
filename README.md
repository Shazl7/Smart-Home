# Smart Home Automation System — AVR ATmega32
Project Overview

This project simulates and controls a smart house using a Master-Slave architecture with UART communication. The system offers manual control and automatic sensor-based control, with persistent storage of device states in EEPROM for recovery after power resets.
The implementation uses ATmega32 microcontrollers, custom hardware drivers, and real-time environmental response, tested both in Proteus simulation and on physical hardware.

<br>

## Table of Contents
- [Project Overview](#project-overview)
- [System Overview](#System-overview)
- [Work Packages](#work-packages)
  - [Work Package 1: Hardware and Communication Setup](#work-package-1-hardware-and-communication-setup)
  - [Work Package 2: Peripheral Driver Development](#work-package-2-peripheral-driver-development)
  - [Work Package 3: System Logic and Modes](#work-package-3-system-logic-and-modes)
  - [Work Package 4: Testing and Deployment](#work-package-4-testing-and-deployment)
- [Technologies Used](#technologies-used)
- [Deliverables](#deliverables)
- [Team Members](#team-members)

<br>

## System Overview

Master Controller (Main Logic Unit)

   - Integrated with LCD display and Keypad
   - Switches between Manual Mode and Auto Mode
   - In Manual Mode: Control each device individually
   - In Auto Mode: Reacts automatically to sensor readings
   - Saves device states to EEPROM for recovery after reset
   - Sends commands to the Slave via UART based on user input or sensor data

<br>
    
Slave Controller

  - Receives and executes instructions from the Master via UART
  - Controls devices:
    💡 Light (LED)
    🌬️ Fan
    📺 TV
    🚿 Water Pump
    🚪 Door
    🪟 Window

   - Reads from sensors:
    🌡️ LM35 — Temperature sensor
    ☀️ LDR — Light sensor

   - Makes smart ON/OFF decisions in Auto Mode

<br>

## Work Packages
Work Package 1: Hardware and Communication Setup

- Objective: Build Master-Slave architecture with UART communication and device wiring.
Deliverables:

   - Proteus simulation schematic

   - Hardware wiring diagram

   - UART communication protocol

<br>

Work Package 2: Peripheral Driver Development

- Objective: Develop custom drivers for hardware components.
Deliverables:

   - ADC driver for sensor input

   - UART driver for serial communication

   - LCD driver for UI

   - Keypad driver for input handling

   - EEPROM driver for state storage
     
<br>

Work Package 3: System Logic and Modes

- Objective: Implement Manual and Auto Mode functionality.
Deliverables:

   - Mode switching logic

   - Sensor-based automation rules

   - EEPROM save/load mechanism

<br>

Work Package 4: Testing and Deployment

- Objective: Verify system operation in simulation and on hardware.
Deliverables:

   - Functional test reports

   - Final hardware prototype

   - Demonstration video

<br>

## Technologies Used
   - Microcontroller: ATmega32
   - Programming Language: C
   - Simulation: Proteus
   - Hardware Components: LCD, Keypad, LM35, LDR, LEDs, Relays, EEPROM
   - Communication Protocol: UART
   - Development Tools: AVR-GCC, Atmel Studio

<br>

## Features Implemented
   - Organized code using structs for device management
   - Custom hardware drivers for key peripherals
   - Real-time environmental response in Auto Mode
   - Persistent device state storage in EEPROM
   - Dual operating modes: Manual & Automatic
   - Fully tested on both Proteus simulation and real hardware

<br>

## Deliverables

   - Proteus simulation files
   - Complete C source code with custom drivers
   - Hardware wiring diagram
   - Project documentation & demonstration video
     
<br>

## Team Members
1. Ahmed Hamed Elsisi
2. Ahmed Hossam Elshazly
3. Mohamed Mohamed Elmohammady
4. Yousef Abdelrahman