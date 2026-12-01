# 🚆 RailSafe CAN
### Dual-ECU Smart Railway Level Crossing Automation System

## 📌 Project Overview
RailSafe CAN is an embedded systems project designed to automate railway level-crossing gates and improve safety. It uses two LPC2129 microcontrollers communicating through the CAN (Controller Area Network) protocol.

## ⚙️ Key Features
- Automatic train entry and exit detection using IR sensors.
- Servo-based automatic gate opening and closing.
- Red and green signal indicators.
- Buzzer alert for road users.
- LCD dashboard for real-time status monitoring.
- CAN-based communication between two ECUs.
- Fail-safe mechanism during CAN communication failure.

## 🏗️ System Architecture

**ECU 1 – Train Detection Unit**
- Monitors IR1 (train entry) and IR2 (train exit).
- Maintains the train count.
- Displays train status on the LCD.
- Transmits train information through CAN.

**ECU 2 – Gate Control Unit**
- Receives train status through CAN.
- Controls the servo-operated railway gate.
- Manages red/green LEDs and buzzer alerts.
- Sends gate status back to ECU1.

## 🔄 Working Principle
1. IR1 detects an approaching train and ECU1 updates the train count.
2. ECU1 sends train information to ECU2 through CAN.
3. ECU2 activates the warning signals and closes the gate.
4. IR2 detects the train leaving the crossing.
5. Once the train count reaches zero, ECU2 reopens the gate and turns off the warning signals.

## 🔌 Hardware Components
- LPC2129 ARM7 Microcontroller × 2
- TJA1050 CAN Transceiver × 2
- IR Sensor Modules × 2
- Servo Motor
- Red and Green LEDs
- Buzzer
- 16×2 LCD Display

## 💻 Software & Tools
- Embedded C
- Keil µVision
- Flash Magic
- CAN Protocol

## 🎯 Applications
- Automated railway level crossings.
- Railway safety monitoring prototypes.
- Embedded CAN communication systems.

---
**Train Detection:** IR Sensors Only (IR1 – Entry, IR2 – Exit). No ultrasonic sensor is used.
