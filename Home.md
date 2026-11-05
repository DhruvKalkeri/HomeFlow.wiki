# HomeFlow — Smart Home Automation

![HomeFlow product prototype]!
<img width="1080" height="1080" alt="IMG-20260314-WA0034" src="https://github.com/user-attachments/assets/e094bcdf-fccd-455e-87bd-d3ab8471c59e" />

**HomeFlow** is an ESP32-based smart-home automation prototype that provides browser-based control of three appliances over a local Wi-Fi network.

The prototype combines embedded firmware, local IP networking, HTTP request handling, relay switching and a browser-based dashboard.

> **Project demonstration:** [Watch HomeFlow on YouTube](https://youtu.be/eD1jUGDrwWQ)

## Project at a glance

| Item | Implementation |
|---|---|
| Controller | ESP32 |
| Development environment | Arduino IDE |
| Network | Local Wi-Fi |
| Communication | HTTP |
| Server | Arduino `WebServer` on port 80 |
| Controlled devices | Lamp, Speaker and Coffee Machine |
| Relay outputs | GPIO 27, GPIO 26 and GPIO 25 |
| Relay logic in supplied sketch | Active LOW (`LOW` = ON, `HIGH` = OFF) |

## Project photograph

The photograph below shows the external HomeFlow-branded enclosure used in the prototype presentation. The internal controller and relay wiring are not visible in this photograph.

![HomeFlow prototype enclosure](HomeFlow-product.jpg)

## Documentation

- [[Project Overview]]
- [[System Architecture]]
- [[Hardware Design]]
- [[Firmware and HTTP API]]
- [[Web Interface]]
- [[Demonstration and Testing]]
- [[Conclusion and Future Scope]]

## Operating principle

1. The ESP32 joins the configured home Wi-Fi network.
2. It starts an HTTP server on port 80.
3. A browser on the same local network sends a request to a device-specific route.
4. The matching firmware handler changes the corresponding GPIO output.
5. The relay input changes state and switches the connected load.

## Important implementation note

The supplied Arduino sketch documents manual ON/OFF control for all three appliances. The dashboard screenshot also shows Timer, Schedule and Log navigation. Their detailed backend implementation was not included in the supplied firmware excerpt, so those functions are not described here as verified firmware features.
