# DL32-S3 Smart Lock Controller — Wiki

Welcome to the documentation for the **DL32-S3**, the newest iteration of the DL32 series of open-source smart door lock controllers. Built around the ESP32-S3-based Wemos S3 Mini board, the DL32-S3 supports both Wi-Fi-connected and standalone offline operation.

This wiki is derived from the official DL32-S3 User Manual (last updated 2026-05-24).

## Getting Started

- [[Hardware Overview|Hardware-Overview]] — PCB layout, power selector switch, and main header pinout
- [[Compatible Accessories|Compatible-Accessories]] — exit buttons, door strikes, Wiegand readers, sensors, SD cards, power supplies
- [[General Functions|General-Functions]] — exit button, doorbell, key management, Wi-Fi setup, SD config upload, factory reset
- [[DIP Switch Settings|DIP-Switch-Settings]] — offline mode, fail-safe mode, silent mode, garage mode

## Configuration & Connectivity

- [[Network Configuration|Network-Configuration]] — static/dynamic IP addressing
- [[Certificate Management|Certificate-Management]] — TLS certificates for MQTT
- [[Web User Interface|Web-User-Interface]] — accessing the built-in web UI
- [[Backup and Restore|Backup-and-Restore]] — full filesystem backup/restore
- [[MQTT Schema|MQTT-Schema]] — topic structure for command/status/keys
- [[FTP Access|FTP-Access]] — accessing internal files via FTP
- [[Configuration Attributes|Configuration-Attributes]] — full reference of `dl32.json` settings

## Control & Updates

- [[Command Reference|Command-Reference]] — full list of serial/MQTT/HTTP commands
- [[Firmware Updates|Firmware-Updates]] — OTA and USB update methods

## Integrations

- [[Garage Opener Integration|Garage-Opener-Integration]] — using a dry-contact relay for garage doors
- [[Home Assistant Integration|Home-Assistant-Integration]] — MQTT lock/cover configuration examples

## Help

- [[Troubleshooting|Troubleshooting]] — common symptoms and fixes
- [[Building from Source|Building-from-Source]] — required 3rd-party libraries and Arduino IDE setup

---

Source code: [github.com/Mark-Roly/dl32-arduino](https://github.com/Mark-Roly/dl32-arduino)
