# Configuration Attributes

The table below details the name, data type, default value, and purpose of all supported `dl32.json` configuration attributes. See [[General Functions|General-Functions]] for how to upload a configuration file.

| Attribute | Type, default | Description |
| --- | --- | --- |
| `wifi_enabled` | bool, `false` | Enables the onboard Wi-Fi client |
| `wifi_ssid` | string | SSID for Wi-Fi network connection |
| `wifi_password` | string | Password for Wi-Fi network connection |
| `mqtt_enabled` | bool, `false` | Enables the onboard MQTT client |
| `mqtt_server` | string | Hostname or IP address of the remote MQTT broker |
| `mqtt_port` | int, `1883` | Network port used for the MQTT broker connection |
| `mqtt_topic` | string, `"dl32s3"` | MQTT topic base used for sub-topics |
| `ha_topic` | string, `"homeassistant"` | MQTT topic used by Home Assistant |
| `mqtt_client_name` | string, `"dl32s3"` | Client name used for the MQTT connection |
| `mqtt_tls` | bool, `false` | Use TLS private key authentication for the broker connection (overrides `mqtt_auth`, `mqtt_user`, `mqtt_password` when true; requires 3 cert/key files — see [[Certificate Management|Certificate-Management]]) |
| `mqtt_auth` | bool, `false` | Use username/password credentials for the MQTT connection (not valid when `mqtt_tls` is enabled) |
| `mqtt_user` | string, `"dl32s3"` | Username for MQTT broker connection (not valid when `mqtt_tls` is enabled) |
| `mqtt_password` | string, `"dl32s3"` | Password for MQTT broker connection (not valid when `mqtt_tls` is enabled) |
| `magsr_present` | bool, `false` | Whether a connected magnetic door sensor should be used |
| `ftp_enabled` | bool, `false` | Enables the onboard FTP service |
| `ftp_user` | string, `"dl32s3"` | Username for FTP connections |
| `ftp_password` | string, `"dl32s3"` | Password for FTP connections |
| `webui_auth` | bool, `false` | Require authentication to access the Web UI |
| `webui_user` | string, `"admin"` | Username for Web UI access |
| `webui_pass` | string, `"lock123"` | Password for Web UI access |
| `exitUnlockDur_S` | int, `5` | Seconds the lock remains unlocked when the exit button is pressed |
| `httpUnlockDur_S` | int, `5` | Seconds the lock remains unlocked when unlocked via the Web UI |
| `keyUnlockDur_S` | int, `5` | Seconds the lock remains unlocked when a valid RFID key is read |
| `cmndUnlockDur_S` | int, `5` | Seconds the lock remains unlocked when unlocked via URL/MQTT/serial command |
| `badKeyLockoutDur_S` | int, `5` | Seconds the unit remains unresponsive (red LED) after an unauthorized key is read |
| `exitButMinThresh_Ms` | int, `50` | Minimum press duration (ms) for the exit button to register an unlock |
| `keyWaitDur_Ms` | int, `1500` | Timeout (ms) between keypad digit presses |
| `garageMomentaryDur_Ms` | int, `500` | Duration (ms) the momentary signal is on in garage mode |
| `addKeyTimeoutDur_S` | int, `10` | Seconds the unit awaits a new card in Key Add Mode before timing out |
| `buzzer_gh` | int | GPIO header pin to reassign the buzzer output to |
| `neopix_gh` | int | GPIO header pin to reassign Neopixel output to (requires external LLC) |
| `lockRelay_gh` | int | GPIO header pin to reassign the lock relay output to |
| `AUXButton_gh` | int | GPIO header pin to reassign the AUX button input to |
| `exitButton_gh` | int | GPIO header pin to reassign the exit button input to |
| `bellButton_gh` | int | GPIO header pin to reassign the bell button input to |
| `magSensor_gh` | int | GPIO header pin to reassign the magnetic door sensor input to |
| `wiegand_0_gh` | int | GPIO header pin to reassign Wiegand 0 input to (requires external LLC) |
| `wiegand_1_gh` | int | GPIO header pin to reassign Wiegand 1 input to (requires external LLC) |
| `pixelBrightness` | int, `1` | RGB Neopixel brightness, 0 (off) to 10 (brightest) |
| `theme` | string, `"orange"` | Web UI color theme — orange, green, yellow, purple, red, blue, pink, aqua, grey |
| `restartTone` | bool, `true` | Play a short restart melody for selected restart events |
| `silentMode` | bool, `false` | Disable all buzzer sounds when true |
| `garageMode` | bool, `false` | Operate in garage mode when true |
| `failSecure` | bool, `true` | When true, controls a Fail Secure (N/O) door strike; when false, a Fail Safe (N/C) strike |
