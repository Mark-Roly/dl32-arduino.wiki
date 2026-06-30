# Firmware Updates

The DL32-S3 controller supports firmware updates to fix bugs and add functionality, via two methods: physical USB connection, or over-the-air (OTA) using Wi-Fi.

## Update Firmware Automatically Using GitHub Latest Release OTA (Recommended)

1. Access the device's Web UI.
2. Click **Update to latest GitHub release**.
3. If successful, the operation takes about a minute, then the unit restarts.
4. The new version is shown in the stats panel after refreshing the page.

## Update Firmware Automatically Using GitHub Specific Release OTA

1. Access the device's Web UI.
2. Navigate to the URL `http://[address]/githubOtaVersionHTTP/[release-number]`.
3. If successful, the operation takes about a minute, then the unit restarts.
4. The new version is shown in the stats panel after refreshing the page.

## Update Firmware Using Firmware File Upload

1. Obtain the latest release (`DL32.bin`) from [github.com/Mark-Roly/DL32](https://github.com/Mark-Roly/DL32).
2. From the device's Web UI, under "Firmware Update", select the `.bin` file.
3. Click **Update**.
4. The update process is shown in a progress bar, then the unit restarts if successful.
5. The new version is shown in the stats panel after refreshing the page.

## Update Firmware Using USB Cable

1. Ensure the 5v selector switch is set to **USB** (see [[Hardware Overview|Hardware-Overview]]).
2. Connect the DL32-S3 to your computer using a data USB-C cable.
3. Obtain the latest source files from [github.com/Mark-Roly/DL32](https://github.com/Mark-Roly/DL32).
4. Open the Arduino IDE (version 2.x or newer, with Espressif ESP32 boards added).
5. Ensure the required 3rd-party libraries are installed — see [[Building from Source|Building-from-Source]] (listed in `dl32.ino` with URLs).
6. Open the source project and ensure `partitions.csv` is present in the project folder.
7. Set the board type to **ESP32S3 Dev Module**.
8. Select the relevant COM port.
9. Set the following upload settings:
   - USB CDC on Boot: Enabled
   - CPU frequency: 240MHz (WiFi)
   - USB DFU on boot: Disabled
   - USB Firmware MSC on boot: Disabled
   - Partition Scheme: Custom
   - Upload Mode: UART0 / Hardware CDC
   - Upload speed: 921600
   - USB Mode: Hardware CDC and JTAG
10. Click **Upload**. The firmware will compile, then flash to the unit.
