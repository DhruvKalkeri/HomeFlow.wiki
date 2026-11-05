# Firmware and HTTP API

## 1. Development environment and libraries

The supplied program is an Arduino-style C++ sketch for the ESP32. It includes:

```cpp
#include <WiFi.h>
#include <WebServer.h>
```

- `WiFi.h` is used to connect the ESP32 to a wireless network.
- `WebServer.h` provides the HTTP server and request-handler interface.

## 2. Network configuration

The firmware declares network credentials and creates a server on port 80:

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

WebServer server(80);
```

Credentials are represented by placeholders in this public documentation. Do not commit a real Wi-Fi password to a public repository.

## 3. GPIO definitions

```cpp
#define RELAY_LAMP    27
#define RELAY_SPEAKER 26
#define RELAY_COFFEE  25
```

| Macro | GPIO | Controlled device |
|---|---:|---|
| `RELAY_LAMP` | 27 | Lamp |
| `RELAY_SPEAKER` | 26 | Speaker |
| `RELAY_COFFEE` | 25 | Coffee Machine |

## 4. Initialization sequence

In `setup()`, the sketch:

1. Starts serial communication at 115200 baud.
2. Configures the three relay GPIO pins as outputs.
3. Writes HIGH to all three outputs as the initial OFF state.
4. Calls `WiFi.begin()` with the configured credentials.
5. Waits until `WiFi.status()` reports `WL_CONNECTED`.
6. Prints the ESP32 local IP address.
7. Registers all six HTTP routes.
8. Starts the server using `server.begin()`.

## 5. Main loop

```cpp
void loop() {
    server.handleClient();
}
```

`handleClient()` allows the web server library to process incoming client requests while the loop continues to run.

## 6. Route registration

```cpp
server.on("/lamp/on", lampOn);
server.on("/lamp/off", lampOff);

server.on("/speaker/on", speakerOn);
server.on("/speaker/off", speakerOff);

server.on("/coffee/on", coffeeOn);
server.on("/coffee/off", coffeeOff);
```

Each route maps an HTTP path to a dedicated handler.

## 7. Device handler pattern

The Lamp ON handler is:

```cpp
void lampOn() {
    digitalWrite(RELAY_LAMP, LOW);
    server.send(200, "text/plain", "Lamp ON");
}
```

The OFF handler is:

```cpp
void lampOff() {
    digitalWrite(RELAY_LAMP, HIGH);
    server.send(200, "text/plain", "Lamp OFF");
}
```

The Speaker and Coffee Machine handlers use the same pattern with their respective GPIO definitions and response text.

## 8. Complete endpoint table

| Appliance | Action | HTTP path | GPIO action | Response |
|---|---|---|---|---|
| Lamp | ON | `/lamp/on` | GPIO 27 = LOW | `Lamp ON` |
| Lamp | OFF | `/lamp/off` | GPIO 27 = HIGH | `Lamp OFF` |
| Speaker | ON | `/speaker/on` | GPIO 26 = LOW | `Speaker ON` |
| Speaker | OFF | `/speaker/off` | GPIO 26 = HIGH | `Speaker OFF` |
| Coffee Machine | ON | `/coffee/on` | GPIO 25 = LOW | `Coffee Machine ON` |
| Coffee Machine | OFF | `/coffee/off` | GPIO 25 = HIGH | `Coffee Machine OFF` |

All handlers return HTTP status code 200 with plain-text response bodies in the supplied code.

## 9. Relay logic

The supplied firmware uses active-LOW control:

- LOW: relay ON
- HIGH: relay OFF

The sketch initializes every relay pin HIGH. Confirm this behavior against the actual relay board before connecting appliances.

## 10. Firmware scope and limitations

The supplied code excerpt implements manual device switching through six HTTP routes. It does not show:

- Authentication or authorization.
- HTTPS/TLS.
- Persistent device-state storage.
- A JSON API.
- Timer or schedule execution.
- Event logging or history storage.
- A watchdog or Wi-Fi reconnection strategy after connection loss.
- A cloud service or remote internet control.

The website screenshot contains Timer, Schedule and Log navigation, but these features should not be described as firmware-backed until their corresponding implementation is documented.
