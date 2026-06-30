# Garage Opener Integration

The DL32-S3 is designed to output 12v to a suitable electric door strike, but it can also operate other devices with a dry contact, such as common garage openers, using a suitable relay add-on.

To use with a garage opener that has a switch/dry contact:

1. Ensure garage mode is enabled by setting DIP switch #4 to ON (see [[DIP Switch Settings|DIP-Switch-Settings]]).
2. Connect a suitable 12v N/O relay to the `STRIKE` terminals using the relay's coil side.
3. Connect the relay's switching side to the garage opener's dry contacts.
4. The DL32-S3 will now show garage-specific functions in the Web UI, and will momentarily actuate the garage opener switch when used.

See also [[Home Assistant Integration|Home-Assistant-Integration]] for garage mode MQTT cover configuration.
