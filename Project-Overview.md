# Project Overview

## 1. Introduction

HomeFlow is a smart-home automation prototype designed to control household appliances through a web-based interface. An ESP32 microcontroller acts as the local control unit. It connects to a Wi-Fi network and runs an HTTP server so that a phone or laptop on the same network can send device-control commands through a browser.

The current supplied firmware implements three independently controlled outputs: Lamp, Speaker and Coffee Machine.

## 2. Motivation

Conventional appliance switching requires a person to operate the physical switch at the appliance location. HomeFlow demonstrates how a local network and embedded controller can provide a browser-based alternative for switching selected loads.

## 3. Objectives

- Establish Wi-Fi connectivity between the ESP32 and the home router.
- Run an HTTP server on the ESP32.
- Define individual ON and OFF endpoints for each appliance.
- Control relay inputs using ESP32 GPIO pins.
- Provide a browser interface for issuing appliance commands.
- Integrate firmware, networking, switching hardware and a web interface into one prototype.

## 4. Scope

The verified firmware scope is manual ON/OFF control of three relay channels. The interface screenshot visibly includes Devices, Timer, Schedule and Log navigation, along with global All On and All Off controls. The submitted code excerpt does not include the implementation of timer, scheduling, history logging or the global controls; these should be documented separately only when their implementation is available.

## 5. System summary

| Layer | Role |
|---|---|
| Browser | Displays controls and sends HTTP requests |
| Wi-Fi router | Connects the client and ESP32 on the local network |
| ESP32 | Hosts the HTTP server and executes route handlers |
| GPIO | Provides logic-level signals to relay inputs |
| Relay module | Switches the connected appliance circuits |
| Appliances | Lamp, Speaker and Coffee Machine |

## 6. Project demonstration

[Watch the HomeFlow demonstration](https://youtu.be/eD1jUGDrwWQ)
