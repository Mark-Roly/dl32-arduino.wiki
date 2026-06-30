# Home Assistant Integration

The DL32-S3 can be integrated with Home Assistant via the Mosquitto MQTT broker.

1. Install and configure the Mosquitto MQTT broker from the Home Assistant add-ons view.
2. Add the relevant MQTT configuration below to your `configuration.yaml` file, replacing the bracketed placeholder values with your DL32-S3's MQTT topic.

### Regular Door Strike Mode (with magnetic door sensor)

```yaml
mqtt:
  lock:
    - name: DL32-S3
      state_topic: "[mqtt_topic]/stat"
      command_topic: "[mqtt_topic]/cmnd"
      payload_unlock: "unlock"
      payload_lock: "unlock"
      state_locked: "locked"
      state_unlocked: "unlocked"
      optimistic: false
```

### Regular Door Strike Mode (without magnetic door sensor)

```yaml
mqtt:
  lock:
    - name: DL32-S3
      state_topic: "[mqtt_topic]/stat"
      command_topic: "[mqtt_topic]/cmnd"
      payload_unlock: "unlock"
      payload_lock: "unlock"
```

### Garage Mode (with relay & magnetic door sensor)

```yaml
mqtt:
  cover:
    - name: DL32-S3_garage
      state_topic: "[mqtt_topic]/stat"
      command_topic: "[mqtt_topic]/cmnd"
      device_class: garage
      payload_open: "garage_open"
      payload_close: "garage_close"
      payload_stop: "garage_toggle"
      state_open: "door_opened"
      state_closed: "door_closed"
      optimistic: false
```

### Garage Mode (with relay only)

```yaml
mqtt:
  cover:
    - name: DL32-S3_garage
      state_topic: "[mqtt_topic]/stat"
      command_topic: "[mqtt_topic]/cmnd"
      device_class: garage
      payload_stop: "garage_toggle"
      optimistic: false
```

3. Save the configuration and restart Home Assistant.
4. If successful, you can add `lock.dl32-s3` to dashboards, expose it to voice assistants, and so on.

See also [[Garage Opener Integration|Garage-Opener-Integration]] and [[MQTT Schema|MQTT-Schema]].
