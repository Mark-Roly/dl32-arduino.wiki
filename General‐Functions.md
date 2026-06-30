# General Functions

## Exit Button

Add an exit button by connecting a momentary button to the `EXIT_SW` pins.

- A press unlocks the door for 5 seconds in normal mode (or toggles/halts the door in garage mode).
- Holding the exit button causes the DL32 to enter Add Key Mode (see [Add a New Key](#add-a-new-key) below).

## Doorbell

Add a doorbell by connecting a momentary button to the `BELL`/`GND` pins of the main header.

- Pressing it plays an audible melody from the onboard speaker.
- Playback can be cancelled by holding the doorbell or exit button.
- A default doorbell sound is included; additional melodies can be obtained from the GitHub repository and selected via the Web UI.

> **Note:** DIP switch #3 (Silent Mode) must be OFF for doorbell functionality to work. See [[DIP Switch Settings|DIP-Switch-Settings]].

## Add a New Key

### Method 1 — Physical

1. Enter Add Key Mode by either:
   - Holding the Exit button for 3 seconds
   - Accessing the Web UI and clicking **Enter Add Key Mode**
   - Issuing the `add_key_mode` command via serial, MQTT, or HTTP
2. Three short beeps will sound and the LED turns purple, indicating the unit is awaiting a new key (times out after 10 seconds if no key is scanned).
3. Add the new key by scanning a new RFID tag or entering a new PIN on the keypad, where applicable.
4. On success, a high-pitched "twinkle" sound plays, the unit returns to normal mode, and the key is now authorized.

### Method 2 — Web UI

1. Access the unit's Web UI.
2. Type the new key into the input field underneath the existing keys.
3. Optionally designate the key as "Single Use" using the checkbox (single-use keys appear with an asterisk and are automatically removed when used).
4. Click **ADD**.
5. On success, a "twinkle" sound plays and the key is authorized.

## Wi-Fi Setup Mode

Enter Wi-Fi Setup Mode by booting the unit while holding the AUX button. Three upward tones sound, and a Wi-Fi hotspot is created:

- SSID: `DL32-WIFI-CONFIG`
- Password: `dl32setup`

Once connected to the hotspot, access the configuration Web UI at `http://192.168.4.1`.

## Upload Configuration from SD Card

1. Prepare a FAT32-formatted microSD card with the desired configuration file. The filename and extension must match exactly (case-sensitive). See [[Configuration Attributes|Configuration-Attributes]] for the full attribute reference. Basic and advanced configuration templates are also linked at the bottom of the main Web UI page.

   Example `dl32.json` file:
   ```json
   // Configuration file for DL32-S3
   // https://github.com/Mark-Roly/dl32-arduino
   // Minimum firmware revision 20250424
   {
       "wifi_enabled": false,
       "wifi_ssid": "wifissid",
       "wifi_password": "wifipass",
       "mqtt_enabled": false,
       "mqtt_server": "192.168.1.123",
       "mqtt_topic": "DL32",
       "mqtt_client_name": "DL32",
       "mqtt_tls": false,
       "mqtt_auth": false,
       "mqtt_user": "mqttuser",
       "mqtt_password": "mqttpass",
       "magsr_present": true,
       "ftp_enabled": false,
       "ftp_user": "ftpuser",
       "ftp_password": "ftppass"
   }
   ```
2. Insert the microSD card into the unit's slot, and power on or restart the unit.
3. Upload the configuration file to onboard storage using one of:
   - Hold the AUX switch for 5 seconds until 5 short beeps sound and the LED turns purple. **Note:** this method also transfers any static addressing, key, or certificate files present on the SD card, and will overwrite matching existing files — the SD card should contain only files you want transferred.
   - Access the Web UI and click **Upload Config SD to DL32**.
   - Issue the `copy_config_sd_to_ffat` command via serial, MQTT, or HTTP.
4. The unit copies the configuration from the SD card to internal storage. On success, a "twinkle" sound plays and the unit reboots; on failure, a low rejected tone plays.
5. The LED reverts to blue once complete.

## Display Unit Statistics

Press the AUX button briefly to output statistics (addressing, uptime, version, storage space) to both the MQTT stats topic and serial output. This information is also shown in the Web UI's stats panel.

## Purge Stored Keys

Authorized keys are stored in `keys.txt` on the unit's internal FAT storage. Purge them using one of:

- Hold the AUX button for 10 seconds until a low, long tone sounds and the LED turns amber.
- Access the Web UI and click **Purge stored keys**.
- Issue the `purge_keys` command via serial, MQTT, or HTTP.

## Single-Use Keys

The unit supports a separate list of single-use keys, which are deleted after use. The same key may appear multiple times in this list (once per use).

To create a single-use key list, create or upload a plain text file named `singleUseKeys.txt` to the device root, with one alphanumeric key per line (same format as `keys.txt`).

## Complete Factory Reset

> **IMPORTANT:** Performing a factory reset requires a new configuration to be uploaded via SD card to restore online features such as the Web UI or MQTT connection.

Factory reset wipes both configuration and stored keys (files on the SD card are unaffected). Use one of:

1. Hold the AUX button for 15 seconds until a high, long tone sounds and the LED turns red.
2. Access the Web UI and click **Purge stored keys**, then **Purge configuration**.
3. Issue the `purge_keys` command followed by `purge_config` via serial, MQTT, or HTTP.
