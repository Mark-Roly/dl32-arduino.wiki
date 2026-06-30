# MQTT Schema

If the unit is configured to use MQTT, it publishes using its client name (`mqtt_client_name`) to a base topic (`mqtt_topic`) containing three sub-topics:

- **`cmnd`** — Commands can be published here. See [[Command Reference|Command-Reference]] for the full list.
- **`stat`** — The device publishes status updates here, such as "unlocked" (also output to serial).
- **`keys`** — Any key scanned or entered via the Wiegand reader is published here.
