# Web Interface

## 1. Dashboard

![HomeFlow web dashboard](
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/b80eeda3-a527-457b-b69d-aaa86e6e4b6a" />
)

The HomeFlow dashboard screenshot shows a browser-based control interface with a dark hero section and a device-control area.

## 2. Visible dashboard elements

- Brand label: `homeflow`.
- Navigation: Devices, Timer, Schedule and Log.
- Status indicator: active device count.
- Summary indicators: active devices, estimated power and next schedule.
- Device area: Lamp, Speaker and Coffee Machine.
- Individual controls: Turn On and Turn Off for each displayed device.
- Global controls: All On and All Off.

## 3. Relationship between the interface and firmware

The supplied firmware provides six routes for individual appliance switching. The corresponding route for an ON or OFF action should be called using the ESP32 local IP address and the relevant path.

| Dashboard device | Firmware ON route | Firmware OFF route |
|---|---|---|
| Lamp | `/lamp/on` | `/lamp/off` |
| Speaker | `/speaker/on` | `/speaker/off` |
| Coffee Machine | `/coffee/on` | `/coffee/off` |

The screenshot is evidence of the visible interface design. The supplied firmware excerpt alone does not establish how the website implements Timer, Schedule, Log, estimated power, or All On/All Off. Those mechanisms require the corresponding website source or additional firmware to document accurately.

## 4. Browser-to-device interaction

1. The user selects a device action in the web interface.
2. The interface sends a request to the ESP32 address on the local network.
3. The ESP32 server matches the requested path.
4. The matching handler writes the corresponding relay GPIO.
5. The handler returns a plain-text response.

## 5. Network requirement

The supplied architecture is local-network based. The browser device must be able to reach the ESP32 IP address through the same Wi-Fi/LAN, unless the router has been configured with another valid route.
