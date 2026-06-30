# Compatible Accessories

## Exit Button

An exit button can be connected to the 2-pin `EXIT_SW` header. Any suitable momentary button can be used.

> **Note:** The exit button is dual-purpose — a short momentary press unlocks the door, while a long 5-second press puts the unit into Add Key Mode.

## 12v Electric Door Strike

The unit interfaces with a standard 12v DC electric door strike. By default it supports normally-open (N/O) fail-secure strikes, but can be configured for N/C fail-safe strikes via [[DIP Switch Settings|DIP-Switch-Settings]].

> **Note:** An N/C fail-safe strike can draw roughly 1A continuously while powered. Consider safety/evacuation factors when choosing a strike for your use case.

## Wiegand Reader

12v Wiegand readers are supported for NFC tag or PIN-based authentication. Both older 125kHz and newer 13.56MHz readers are supported. Data is sent via the `W0` and `W1` pins.

## Magnetic Door Sensor

Magnetic reed-type sensors are supported — these should be 2-wire, normally-open, passive types.

## Micro SD Card

Micro SD cards are used for configuration management, such as uploading JSON config files. Cards should be 32GB or less and formatted as FAT32.

## 12v DC Power Supply

Power supplies should be 12v DC with a minimum 2A regulated rating, inner contact positive, outer contact negative, 5.5mm outer diameter and 2.5mm inner diameter.
