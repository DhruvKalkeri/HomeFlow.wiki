# Demonstration and Testing

## 1. Video demonstration

[![Watch the HomeFlow project demonstration](https://img.youtube.com/vi/eD1jUGDrwWQ/hqdefault.jpg)](https://youtu.be/eD1jUGDrwWQ)

**Video:** https://youtu.be/eD1jUGDrwWQ

## 2. Firmware-derived functional test plan

The six HTTP routes in the supplied firmware provide the following test cases:

| Test | Request path | Expected firmware action | Expected response |
|---|---|---|---|
| Lamp ON | `/lamp/on` | GPIO 27 LOW | `Lamp ON` |
| Lamp OFF | `/lamp/off` | GPIO 27 HIGH | `Lamp OFF` |
| Speaker ON | `/speaker/on` | GPIO 26 LOW | `Speaker ON` |
| Speaker OFF | `/speaker/off` | GPIO 26 HIGH | `Speaker OFF` |
| Coffee ON | `/coffee/on` | GPIO 25 LOW | `Coffee Machine ON` |
| Coffee OFF | `/coffee/off` | GPIO 25 HIGH | `Coffee Machine OFF` |

These are expected outcomes derived from the code. They should not be interpreted as independently measured test results.

## 3. Suggested validation procedure

1. Power the ESP32 using a suitable regulated supply.
2. Open the serial monitor at 115200 baud.
3. Confirm that the ESP32 connects to the configured Wi-Fi network.
4. Record the local IP printed by `WiFi.localIP()`.
5. From a browser on the same network, request each ON and OFF endpoint.
6. Check the returned HTTP response text.
7. Verify the corresponding relay-channel state using a safe low-voltage test setup before any mains-connected appliance test.
8. Record observed results, issues and corrective actions.

## 4. Results table to complete from actual testing

| Device | ON route checked | OFF route checked | Relay state observed | Load response observed |
|---|---|---|---|---|
| Lamp | To be recorded | To be recorded | To be recorded | To be recorded |
| Speaker | To be recorded | To be recorded | To be recorded | To be recorded |
| Coffee Machine | To be recorded | To be recorded | To be recorded | To be recorded |

## 5. Safety and verification

Test relay control using a safe low-voltage load where possible. Mains-connected appliance tests require properly rated relays, isolation, enclosure, wiring and qualified supervision.
