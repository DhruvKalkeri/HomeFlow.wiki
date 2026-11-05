# Hardware Design

## 1. Hardware overview

The hardware system consists of an ESP32 development board, relay switching channels and the appliances to be controlled. The ESP32 provides the control logic. The relay module provides electrical switching between the control side and the load side.

## 2. ESP32 controller

The ESP32 is used as the central controller because the supplied firmware uses its Wi-Fi capability and general-purpose input/output pins. The Arduino `WiFi.h` and `WebServer.h` libraries provide network connectivity and HTTP server functionality.

The supplied GPIO assignments are:

| Channel | Appliance | ESP32 GPIO |
|---|---|---:|
| 1 | Lamp | 27 |
| 2 | Speaker | 26 |
| 3 | Coffee Machine | 25 |

## 3. Relay control logic

In the supplied sketch, each relay output is configured as an output and initialized HIGH:

```cpp
pinMode(RELAY_LAMP, OUTPUT);
pinMode(RELAY_SPEAKER, OUTPUT);
pinMode(RELAY_COFFEE, OUTPUT);

digitalWrite(RELAY_LAMP, HIGH);
digitalWrite(RELAY_SPEAKER, HIGH);
digitalWrite(RELAY_COFFEE, HIGH);
```

The individual handlers write LOW to switch a relay ON and HIGH to switch it OFF. This is active-LOW control as implemented in the supplied sketch.

| GPIO output | Meaning in supplied firmware |
|---|---|
| LOW | Relay ON |
| HIGH | Relay OFF |

The exact electrical interface must be checked against the relay-board design and its input requirements.

## 4. Product photograph

![HomeFlow product enclosure](HomeFlow-product.jpg)

The image shows the HomeFlow-branded external enclosure. It is the project product photograph, not an internal circuit photograph.

## 5. Reference component photographs

The following reference images are included to illustrate typical components. They are not photographs of the exact components used in this HomeFlow build.

### ESP32 development board — reference

![ESP32 development board reference](https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/ESP32_Espressif_ESP-WROOM-32_Dev_Board.jpg/1280px-ESP32_Espressif_ESP-WROOM-32_Dev_Board.jpg)

Source: Wikimedia Commons, file page: https://commons.wikimedia.org/wiki/File:ESP32_Espressif_ESP-WROOM-32_Dev_Board.jpg

### Relay module — reference

![Single-channel relay module reference](https://upload.wikimedia.org/wikipedia/commons/thumb/5/56/SRD-05VDC-SL-C_5V_one-channel_relay_module.jpg/1280px-SRD-05VDC-SL-C_5V_one-channel_relay_module.jpg)

Source: Wikimedia Commons, file page: https://commons.wikimedia.org/wiki/File:SRD-05VDC-SL-C_5V_one-channel_relay_module.jpg

## 6. Wiring documentation limitation

No internal circuit photograph or verified HomeFlow schematic has been supplied. Therefore, GPIO-to-relay signal assignments are documented from the firmware, but relay-module input wiring, relay supply, contact wiring and appliance-side AC wiring are not inferred.

A generic ESP32 relay tutorial can be used for conceptual study: https://esp32io.com/tutorials/esp32-relay

**Electrical safety:** Do not copy generic mains wiring directly. Relay contact ratings, isolation distances, fusing, enclosure, wire gauge and supply requirements must be checked for the actual load. AC wiring should be verified by a qualified person.
