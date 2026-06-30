# Command Reference

The unit responds to a set of basic commands issued via Serial, HTTP, or MQTT.

## Issuing Commands via Serial Terminal

Connect a USB cable between the unit and your computer, and use a terminal app that supports serial. Connect to the assigned virtual serial port at baud rate **115200**.

## Issuing Commands via MQTT

Send commands to the MQTT broker on topic `[mqtt_client_name]/cmnd`. See [[MQTT Schema|MQTT-Schema]].

## Issuing Commands via HTTP

Issue commands using the URL:

```
http://[device_address]/serial/[command]
```

## Command List

| Command | Description |
| --- | --- |
| `add-key <key>` | Add a new authorized key |
| `add-key-mode` | Enter the mode to add a new authorized key |
| `add-random-single-use-keys <number>` | Add a number of random single-use keys |
| `add-single-use-key <key>` | Add a single-use key |
| `copy-config-sd-to-ffat` | Copy the configuration from SD card to onboard storage |
| `copy-keys-sd-to-ffat` | Copy the keys file from the SD card to onboard storage |
| `garage-close` | Close the garage door when garage mode is enabled |
| `garage-open` | Open the garage door when garage mode is enabled |
| `garage-toggle` | Toggle the state of the garage door when garage mode is enabled |
| `github-ota` | Trigger an over-the-air update using the latest GitHub release |
| `list-commands` | Publish a list of supported commands to MQTT topic `/stat` and serial |
| `list-ffat` | List files currently stored on the device's filesystem to serial |
| `list-keys` | Output a list of authorized keys to serial |
| `list-sd` | List files currently stored on an inserted SD card to serial |
| `purge-addressing` | Purge saved static IP addressing |
| `purge-config` | Purge saved configuration |
| `purge-keys` | Purge authorized saved keys |
| `reboot` | Restart the device |
| `restart` | Restart the device |
| `ring-bell` | Ring the doorbell |
| `show-config` | Output the contents of the onboard configuration JSON to serial |
| `show-version` | Display the firmware version (YYYYMMDD) to serial |
| `simulate-key <key>` | Simulate the input of a specific key |
| `stats` | Output stats including uptime, addressing, and version to the stats MQTT topic and serial |
| `unlock` | Unlock the door strike |
