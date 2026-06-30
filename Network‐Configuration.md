# Network Configuration

By default, the unit obtains dynamically-assigned IP addressing via DHCP. If a valid `addressing.json` file is present in the device's FFAT root, static IP addressing is used instead.

Example `addressing.json` file:

```json
{
  "localIP": "192.168.1.242",
  "subnetMask": "255.255.255.0",
  "gatewayIP": "192.168.1.1"
}
```

## Transfer Static Addressing File to FFAT from SD Card

1. Create the static addressing file on the root of a FAT32-formatted SD card, named `addressing.json`, following the syntax above.
2. Insert the card into the unit's SD card slot.
3. Transfer the file to internal FFAT storage by either:
   - Navigating to the Web UI and clicking **Upload static addressing SD to DL32**, or
   - Holding the AUX button for 5 seconds until 5 short beeps sound and the LED turns purple.

> **IMPORTANT:** In addition to `dl32.json`, the AUX button method also transfers any `addressing.json` or `keys.txt` files present on the SD card to internal storage, overwriting any pre-existing files. The default gateway IP address is also used for DNS resolution. Flashing invalid static addressing information may make the device inaccessible on the network and could require a factory reset.

## Convert Current Dynamic IP Addressing to Static

A unit that has successfully joined a Wi-Fi network with DHCP-assigned addressing can store that addressing internally as static. Navigate to the Web UI and click **Save current addressing as static**. A restart is required for the address to display as static.

## Static/Dynamic Web UI Indicator

The Web UI footer displays the current IP address followed by a single-letter notation in parentheses — "D" for dynamic or "S" for static.

## Removing Static Addressing

Static addressing can be removed using one of:

- Navigate to the Web UI and click **Purge static addressing**.
- Issue the `purge_addressing` command via serial, HTTP, or MQTT.
- Perform a factory reset (this also purges configuration, keys, and certificates).
