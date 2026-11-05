# System Architecture

## 1. Architecture overview

HomeFlow uses a local client–server architecture. The browser is the client. The ESP32 is the server and hardware controller. Both communicate through the same Wi-Fi network.

## 2. Functional flow

```text
Phone / Laptop browser
        |
        | HTTP request to ESP32 local IP
        v
   Home Wi-Fi router
        |
        v
   ESP32 HTTP server
        |
        | Route matching
        v
  Device handler function
        |
        | digitalWrite(GPIO, state)
        v
    Relay input channel
        |
        | Contact changes state
        v
  Connected appliance
```

## 3. Communication sequence

1. **Network association:** `WiFi.begin(ssid, password)` starts the ESP32 connection process.
2. **Connection wait:** The firmware checks `WiFi.status()` until `WL_CONNECTED` is reported.
3. **Address reporting:** `WiFi.localIP()` prints the assigned local IP address to the serial monitor.
4. **HTTP route registration:** `server.on()` associates a URL path with a handler function.
5. **Server start:** `server.begin()` starts the server.
6. **Request processing:** `server.handleClient()` is called in `loop()` to process incoming browser requests.
7. **Output action:** The handler writes the corresponding relay-control GPIO to LOW or HIGH.
8. **HTTP response:** `server.send(200, "text/plain", ...)` returns a status response to the client.

## 4. Endpoint map

| Device | ON endpoint | OFF endpoint |
|---|---|---|
| Lamp | `/lamp/on` | `/lamp/off` |
| Speaker | `/speaker/on` | `/speaker/off` |
| Coffee Machine | `/coffee/on` | `/coffee/off` |

The full request URL uses the IP address printed by the ESP32, followed by the route. Example format:

`http://<ESP32-IP>/lamp/on`

Use the actual IP address reported by the running board. It can change when the router assigns a different DHCP lease.

## 5. Network boundary

The supplied sketch creates a local HTTP server. It does not include HTTPS, authentication, encryption, remote cloud access or internet-based control. The described operation is therefore limited to clients that can reach the ESP32 on the local network, subject to router configuration.
