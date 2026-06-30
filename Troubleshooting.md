# Troubleshooting

| Symptom | Try this... |
| --- | --- |
| Unit behaves unreliably (restarts, phantom button presses, failed OTA updates) | Check that the power supply is sufficient and of high quality — low-quality power supplies have been observed to cause random restarts, phantom button presses, and failed OTA updates. Ensure the unit is not in close proximity to devices with strong magnetic fields (doorbell coils, speakers, etc). Check that you are running the latest firmware release at [github.com/Mark-Roly/dl32-arduino](https://github.com/Mark-Roly/dl32-arduino). |
| Unit will not connect to Wi-Fi | Check that DIP switch #1 (Force Offline Mode) is set to OFF. Ensure your Wi-Fi network supports devices on the 2.4GHz frequency. Ensure the configuration file contains the correct SSID/password values, uses valid JSON syntax, and re-flash using the SD card + AUX button method. Check that Wi-Fi signal strength is sufficient for the device location. |
| Unit connects to Wi-Fi but will not connect to the MQTT broker | Ensure the configuration file contains correct MQTT attribute values, including whether authentication is required, uses valid JSON syntax, and re-flash using the SD card + AUX button method. |
| Device not recognized when connected via USB for serial or firmware updates | Confirm the USB cable supports both power and data. Ensure the latest CH340 drivers are installed — available at [wemos.cc](https://www.wemos.cc/en/latest/ch340_driver.html). |
| External buttons/sensors have no effect | Check wiring for correct connections and (where relevant) polarity. |
| Unit is silent (no beeps) | Ensure DIP switch #3 (Silent Mode) is set to OFF. |
| Door strike only unlocks for a short moment | Ensure DIP switch #4 (Garage Mode) is set to OFF. |
| When powered, the door is unlocked by default and only locks when it's supposed to unlock | You may have a Fail-Safe type electric door strike. Toggle DIP switch #2 (Fail-Safe Mode) to ON, and review the considerations in [[DIP Switch Settings|DIP-Switch-Settings]]. |
| SD card file uploads not working, or unit cannot read SD card | Ensure the SD card is 32GB or smaller and formatted as FAT32. Check the content and syntax of configuration/key files — filenames are case-sensitive. |
| Connection to TLS MQTT brokers is failing | Ensure the required files `ca.crt` (plus `client.crt` and `client.key` for client cert auth) are present on the device's internal partition in PEM format with correct names. Verify them in the Web UI's file management view (click **View** to check contents). See [[Certificate Management|Certificate-Management]]. |
