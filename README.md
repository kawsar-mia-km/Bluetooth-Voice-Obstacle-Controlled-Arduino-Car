# Smart Bluetooth-Controlled Arduino Car

**Course:** CSE-316: Peripheral & Interfacing Lab  
**University:** University of Asia Pacific  
**Student:** Kawsar Mia | ID: 22101060  

## Project Overview
A DIY wireless robotic car controlled via smartphone using Bluetooth,
voice commands, and autonomous obstacle avoidance.

## Features
- **Bluetooth Control Mode** — Forward, backward, left, right, stop via smartphone app
- **Voice Control Mode** — Hands-free control using voice commands
- **Obstacle Avoidance Mode** — Autonomous navigation using ultrasonic sensor

## Components
| Component | Quantity | Cost (BDT) |
|---|---|---|
| Arduino UNO R3 with Cable | 1 | 650 |
| L293D Motor Shield | 1 | 175 |
| HC-06 Bluetooth Module | 1 | 650 |
| HC-SR04 Ultrasonic Sensor | 1 | 99 |
| 4-Wheel Chassis with DC Motors | 1 | 920 |
| Servo Motor SG90 | 1 | 140 |
| Li-Ion Battery 18650 3.7V | 2 | 170 |
| Battery Charger | 1 | 180 |
| Other Components | - | 253 |
| **Total** | | **3,237** |

## Folder Structure
```
Bluetooth-Controlled-Arduino-Car/
├── code/
│   └── main.ino        ← Arduino source code
├── report/
│   └── Final_Report_Robotic_Car.pdf
└── README.md
```

## How to Run
1. Install [Arduino IDE](https://www.arduino.cc/en/software)
2. Install `AFMotor` and `Servo` libraries
3. Open `code/main.ino` in Arduino IDE
4. Connect Arduino UNO via USB
5. Upload the code

## References
- Programming Arduino: Getting Started with Sketches — Simon Monk
- Arduino: A Technical Reference — J. M. Hughes
- https://www.arduino.cc/
