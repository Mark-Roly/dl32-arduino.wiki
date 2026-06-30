# Hardware Overview

## Introduction

The DL32-S3 is the newest iteration of the DL32 series of open-source smart door lock controllers. Built around the ESP32-S3-based Wemos S3 Mini board, it can operate in either Wi-Fi-connected or standalone offline mode.

## Features

- Wi-Fi connectivity with dynamic or static IP addressing
- MQTT pub/sub functionality, including TLS-encrypted connections
- FTP server functionality
- Integration with compatible smart-home platforms such as Home Assistant
- Over-the-air firmware updates (via Web UI file upload or pull latest from GitHub)
- Micro SD card slot for easy upload of configuration and keys
- Wiegand RFID/keypad connectivity
- Web-based user interface, including key management
- RGB indicator LED
- Multi-pitch onboard buzzer
- Mode-selecting DIP switches
- Text-based command support via serial, MQTT, and HTTP
- Door sensor input
- Doorbell function with custom melodies
- Extendable GPIO header for add-ons

## PCB Layout

(Hardware rev 20240812)

The board includes:

- Multi-component interface header (key reader, doorbell button, and door sensor)
- 12v electric door strike screw terminal interface
- Exit button external switch header
- Exit button tactile switch
- Operation mode DIP switches
- AUX tactile button
- ESP power source selector
- 12v barrel jack power input
- MicroSD card slot
- Buzzer speaker
- Wemos S3 Mini ESP32-S3 module

## 5v Power Selector Switch

> **IMPORTANT:** Improper use of the 5v selector switch may damage the unit!

The 5v selector switch chooses the power source for the ESP unit and other 5v components:

- **CONV** — Use under normal conditions, where the 12v barrel jack powers the device and no USB is plugged into the ESP unit (5v supplied by the onboard 12v-to-5v converter).
- **USB** — Use when both the 12v barrel connector AND the ESP USB will be plugged in (e.g. when accessing the serial terminal), with 5v supplied by the USB cable.

Setting this switch to **CONV** while a USB cable is plugged into the ESP may cause irreversible damage to the unit.

## Main Header Pinout

The main header includes:

- `+12v` — supply for Wiegand reader module
- `GND` — ground pin for Wiegand reader module
- `W0` — signal wire for Wiegand reader module
- `W1` — signal wire for Wiegand reader module
- Bell sensor wire for doorbell button
- Ground pin for doorbell button
- Sensor wire for magnetic door sensor
- Ground pin for magnetic door sensor
