# Smart Home Embedded System

## Overview

This project implements a **Smart Home Embedded System** using **ATmega32 AVR microcontrollers**. The system is divided into two microcontrollers (Master and Slave) communicating through **SPI (Serial Peripheral Interface)**.

The project provides a simple and secure smart home solution that allows users to control home devices through a password-protected interface.

---

## Features

* Password authentication
* LCD user interface
* Keypad input
* SPI communication between Master and Slave
* Home appliance control
* Servo motor door lock
* Temperature monitoring
* LED control
* EEPROM password storage

---

## Hardware Components

* ATmega32 Microcontroller
* LCD 16x2
* Keypad
* Servo Motor
* LM35 Temperature Sensor
* LEDs
* Buzzer
* SPI Communication

---

## Software

* Embedded C
* Atmel Studio
* Proteus

---

## Project Structure

```
Smart-Home-Embedded-System
│
├── Firmware
│   ├── Master
│   └── Slave
│
├── Hardware
│   └── Proteus
│── Demo
├── README.md
└── .gitignore
```

---

## How to Run

1. Open the Master and Slave projects using Atmel Studio.
2. Build both projects.
3. Load the generated HEX files into the Proteus simulation.
4. Run the simulation.

---

## Author

**Shahd Saied**
**Ahmed Amir**