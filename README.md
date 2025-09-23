# NeoLink STM32 Interface Board

## Table of contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Specifications](#specifications)
- [Hardware Design](#hardware-design)
- [Applications](#applications)
---
## Project Overview

The NeoLink STM32 Interface Board is a versatile, compact development module integrating multiple communication protocols for real-time embedded systems. It combines the STM32 microcontroller with Wi-Fi, Bluetooth, EEPROM, and 2.4 GHz modules, making it ideal for IoT, industrial automation, and sensor network applications.

---

## Features

- **STM32 Microcontroller**  
  A 32-bit ARM Cortex-M3 processor running at 72 MHz. Built-in Flash memory and SRAM provide space for program storage and runtime data. Equipped with GPIO, UART, SPI, and I²C interfaces for sensor and module connectivity.

- **Wi-Fi Interface (ESP-12S)**  
  Supports IEEE 802.11 b/g/n standards. Connected via UART. Operates at ~3.0-3.6 V. Enables wireless internet/data communication.

- **2.4 GHz Interface (NRF24L01+)**  
  For short-range, low power wireless communication. SPI interface. Supports data rates up to 2 Mbps. Excellent for energy efficient networking.

- **Bluetooth Module (HC-05 / HC-06)**  
  UART-based serial communication. Operates at 3.3 V. Enables bidirectional data flow.
---


## Specifications

- **Microcontroller:** STM32F103C8T6 (ARM Cortex-M3, 72 MHz)
- **PCB:** 2-layer custom design
- **Memory:** External EEPROM support
- **Interfaces:** UART, SPI, I²C, GPIO
- **Wireless Modules:** ESP-12S, HC-05/06 Bluetooth, NRF24L01+
- **Clock Frequency:** 8 MHz external crystal
- **Programming & Debugging:** SWD interface, USB connectivity
- **Operating Voltage:** 3.3V (regulated from 5V input)

---

## Hardware Design

- **Schematics** – Available in `/hardware/schematics/`
- **PCB Layout** – Gerber and CAD files in `/hardware/pcb-layout/`
- **Bill of Materials (BOM)** – Component list in `/hardware/BOM/`

## Applications

| Category              | Examples                                                                 |
|-----------------------|---------------------------------------------------------------------------|
| **IoT Devices**       | Smart home automation, appliances, HVAC, security systems                |
| **Industrial Automation** | Real-time process monitoring and control                              |
| **Robotics**          | Wireless control of autonomous robots and drones                         |
| **Telemetry Systems** | Agriculture, weather monitoring, sensor networks                         |
| **Wearables**         | Fitness trackers, smart devices                                          |
| **Education**         | Embedded prototyping and learning platforms                              |
| **Smart Cities**      | Data acquisition for traffic and utilities                               |


