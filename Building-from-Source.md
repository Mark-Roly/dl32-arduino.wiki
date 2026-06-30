# Building from Source

The DL32-S3 firmware is open-source and available at [github.com/Mark-Roly/dl32-arduino](https://github.com/Mark-Roly/dl32-arduino).

For USB-based firmware flashing instructions, see [[Firmware Updates|Firmware-Updates]].

## 3rd Party Libraries Required

The following 3rd-party libraries are required when compiling the firmware from source:

| Library | Author | Source |
| --- | --- | --- |
| `Arduino.h` | Arduino | https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino |
| `esp_system.h` | Espressif | — |
| `WiFi.h` | Ivan Grokhotkov | https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi |
| `WebServer.h` | Ivan Grokhotkov | https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer |
| `SPI.h` | Hristo Gochkov | https://github.com/espressif/arduino-esp32/blob/master/libraries/SPI |
| `PubSubClient.h` | Nick O'Leary | https://github.com/knolleary/pubsubclient |
| `FastLED.h` | FastLED | https://github.com/fastled/fastled |
| `Wiegand.h` (YetAnotherArduinoWiegandLibrary) | Paulo Raca | https://github.com/paulo-raca/YetAnotherArduinoWiegandLibrary |
| `ArduinoJson.h` | Benoit Blanchon | https://arduinojson.org |
| `Ticker.h` | Bert Melis | https://github.com/espressif/arduino-esp32/blob/master/libraries/Ticker |
| `uri/UriRegex.h` | Espressif | https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer |
| `uptime_formatter.h` (Uptime-Library) | YiannisBourkelis | https://github.com/YiannisBourkelis/Uptime-Library |
| `FS.h` | Ivan Grokhotkov | https://github.com/espressif/arduino-esp32/blob/master/libraries/FS |
| `FFat.h` | Espressif | https://github.com/espressif/arduino-esp32/blob/master/libraries/FFat |
| `SD.h` | Espressif | https://github.com/espressif/arduino-esp32/blob/master/libraries/SD |
| `SimpleFTPServer.h` | Renzo Mischianti | https://mischianti.org/category/my-libraries/simple-ftp-server/ |
| `Update.h` | Hristo Gochkov | https://github.com/espressif/arduino-esp32/tree/master/libraries/Update |
| `WiFiClientSecure.h` | Evandro Luis Copercini | https://github.com/espressif/arduino-esp32/blob/master/libraries/NetworkClientSecure/ |
| `vector` | C++ standard library | https://github.com/espressif/arduino-esp32 |
| `algorithm` | C++ standard library | https://github.com/espressif/arduino-esp32 |
| `HTTPClient.h` | Markus Sattler | https://github.com/espressif/arduino-esp32/tree/master/libraries/HTTPClient |
| `ESPmDNS.h` | Hristo Gochkov | https://github.com/espressif/arduino-esp32/tree/master/libraries/ESPmDNS |
| `math.h` | GNU ISO C++ Library | — |
| `esp_timer.h` | Espressif | — |
| `driver/gpio.h` | Espressif | — |
