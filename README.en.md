<div align="center">
<h1>RemoteEnv-MCU</h1>
<p>IoT environment collection and remote replay firmware for ESP8266 / ESP32-C3 (Collector + Client)</p>
<img alt="PlatformIO" src="https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white"> <img alt="ESP8266" src="https://img.shields.io/badge/ESP8266-NodeMCU%20v2-E7352C"> <img alt="ESP32" src="https://img.shields.io/badge/ESP32--C3-DevKitM--1-E7352C"> <img alt="WebSocket" src="https://img.shields.io/badge/Transport-WS%20%2F%20WSS-2E7D32"> <img alt="License" src="https://img.shields.io/badge/License-Not%20Provided-lightgrey">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

**RemoteEnv-MCU** keeps the **Collector** and **Client** firmwares in one repository for device integration, protocol validation, IoT data collection and controlled environment replay:

- **Collector**: joins Wi-Fi and a WS/WSS server, periodically scans the local Wi-Fi airspace and uploads SSID / BSSID / RSSI / channel / encryption to RemoteEnvServer;
- **Client**: connects as a Consumer, pulls the device list, subscribes to a selected device's `wifi` snapshots and replays them locally via Wi-Fi Beacons or BLE advertisements;
- **Device management**: first boot or a long press on GPIO0 opens a configuration AP with a login-protected local page for Wi-Fi, server, token, device ID and admin password.

The repository ships both **ESP8266** and **ESP32-C3** firmwares; the ESP32-C3 Client additionally supports BLE advertisement replay.

> [!WARNING]
> The firmware actively scans nearby Wi-Fi and (on the Client side) simulates Beacon/BLE transmissions. Radio transmission, channel occupancy and data replay must comply with local radio regulations and your test environment's rules. Use it only on devices, networks and servers you own or are explicitly authorized to use.

## Features

| Module | Capability |
| --- | --- |
| Collector | Wi-Fi scan and structured upload (`environment_data`) |
| Collector | WS/WSS auth, application heartbeat, reconnect |
| Collector | NTP time sync; defers upload while time is invalid |
| Client | Consumer auth, `device_list` parsing, online-first ordering |
| Client | `subscribe` / `refresh`, automatic recovery after disconnect |
| Client | Wi-Fi Beacon replay (25 ms interval, channel dwell) |
| Client | ESP32-C3 BLE advertisement replay (raw AD bytes) |
| Device management | Config AP `RemoteEnv-Setup-<ChipID>`, first-boot admin password |
| Security | Cookie session (30 min), HttpOnly, SameSite=Strict |
| Operations | 115200 serial logs, `/panel` runtime page, LED status |
| Compatibility | ESP8266 `nodemcuv2`; ESP32-C3 `esp32-c3-devkitm-1` |

## Requirements

| Item | Requirement |
| --- | --- |
| Board | ESP8266 NodeMCU v2 / ESP-12E, or ESP32-C3-DevKitM-1 |
| Connection | USB data cable + USB-UART driver |
| Toolchain | VS Code + PlatformIO (recommended), or Arduino IDE / Arduino CLI |
| Libraries | `links2004/WebSockets ^2.4.1`, `bblanchon/ArduinoJson ^7.4.2`; ESP32-C3 also needs `h2zero/NimBLE-Arduino ^2.3.6` |
| Server | A reachable RemoteEnvServer instance and a test token |
| Host | Windows / Linux / macOS |

Serial monitor speed is fixed at `115200`.

## Installation

<details>
<summary>PlatformIO (recommended)</summary>

```powershell
# Collector (ESP8266)
cd RemoteEnvCollector\ESP8266
pio run -e nodemcuv2

# Collector (ESP32-C3)
cd ..\ESP32C3
pio run -e esp32c3

# Client (ESP8266)
cd ..\..\RemoteEnvClient\ESP8266
pio run -e nodemcuv2

# Client (ESP32-C3)
cd ..\ESP32C3
pio run -e esp32c3
```

PlatformIO installs platforms and libraries from `platformio.ini` automatically. Build outputs go to `.pio/build/<env>/`.

</details>

<details>
<summary>Arduino CLI</summary>

```powershell
# Run inside the project directory that contains src/main
arduino-cli compile --fqbn esp8266:esp8266:nodemcuv2 src/main
# ESP32-C3
arduino-cli compile --fqbn esp32:esp32:esp32c3 src/main
```

Install `WebSockets`, `ArduinoJson` (and `NimBLE-Arduino` for ESP32-C3) first.

</details>

## Quick Start

```powershell
# 1. List serial ports
pio device list

# 2. Flash (replace COMx with the real port)
cd RemoteEnvCollector\ESP8266
pio run -e nodemcuv2 -t upload --upload-port COMx

# 3. Serial log
pio device monitor --port COMx --baud 115200
```

1. With no configuration the device starts the config AP `RemoteEnv-Setup-<ChipID>`;
2. Join that AP and open `http://<AP_IP>/` as printed in the serial log;
3. Set an admin password (at least 8 characters) on first entry, then fill in Wi-Fi, WS/WSS URL, token and device ID;
4. Saving reboots the device, which then connects to the server;
5. Check connection, auth and upload state on `/panel`.

> [!WARNING]
> The config AP uses a fixed default password from the `kApPassword` constant. Set a strong admin password after the first configuration and complete provisioning in a trusted environment; avoid exposing the config AP in public places.

## Usage

### Collector

- Auth message: `type=auth`, `role=collector`, `token`, `device_id`, with `device.capabilities=["wifi"]`;
- After a successful auth it periodically sends `environment_data`;
- Upload requires a valid NTP time (`timestamp` in epoch milliseconds); otherwise it logs “waiting for NTP” and skips;
- Each scan calls `WiFi.scanNetworks(false, true)` and `scanDelete()` after sending;
- Heartbeat: periodically sends `{"type":"ping"}` after auth;
- LED: short blink after connecting and authenticating.

### Client

- Auth message: `role=consumer`, `device.capabilities=["wifi_beacon"]` (ESP32-C3 also advertises `bluetooth_advertise`);
- On `device_list` it parses `device_id` / `name` / `online` and puts online devices first;
- Selecting a device sends `subscribe` with `data_types=["wifi"]`;
- On `environment_data` it matches `data.device_id` and updates the snapshot;
- ESP8266 uses `BeaconSimulator` to emit Wi-Fi Beacons; ESP32-C3 uses `BeaconSimulator` + `BleAdvertiser`;
- The data-source page falls back to HTTP polling `/api/devices` and `/api/latest-data` when WebSocket frames time out.

### Local management pages

| Path | Method | Notes |
| --- | --- | --- |
| `/`、`/config` | GET | Config page (login required) |
| `/login` | GET/POST | Admin password login |
| `/setup-password` | GET/POST | First-boot admin password |
| `/logout` | POST | Log out |
| `/save` | POST | Save Wi-Fi / server / token / device ID |
| `/panel` | GET | Runtime status panel |
| `/devices` | GET | Device selection (Client) |
| `/select` | POST | Select a device to subscribe (Client) |
| `/page` | POST | Device list pagination (ESP32-C3 Client) |
| `/connect` | POST | Connection test (ESP32-C3 Client) |
| `/data-test` | POST | Data test (ESP32-C3 Client) |

The session cookie is `REMOTENV_SESSION` with `Max-Age=1800`, `HttpOnly`, `SameSite=Strict`, `Path=/`.

## How It Works

```mermaid
graph TD
    A[Collector firmware] -->|auth role=collector| B[RemoteEnvServer]
    A -->|environment_data wifi| B
    C[Client firmware] -->|auth role=consumer| B
    C -->|subscribe / refresh| B
    B -->|device_list| C
    B -->|environment_data| C
    C --> D[BeaconSimulator Wi-Fi Beacon]
    C --> E[BleAdvertiser BLE advertiser ESP32-C3]
    A --> F[WiFi.scanNetworks]
    C --> G[Local management page cookie session]
```

> Data-flow diagram (experimental); the `main.ino` files and headers are authoritative.

**Collector state machine**

1. Read EEPROM configuration at boot (magic `0x52454332`);
2. No config or a long GPIO0 press → start the config AP and HTTP server;
3. With config → join Wi-Fi → open WebSocket → send `auth`;
4. On `auth_result.success=true` → periodic scan and upload;
5. Disconnect → non-blocking reconnect; auth timeout → re-authenticate.

**Client replay**

- `BeaconSimulator` rotates networks at 25 ms intervals with channel dwell;
- The ESP32-C3 `BleAdvertiser` rotates BLE devices at 25 ms intervals, rebuilding advertisements while preserving raw AD bytes;
- A single-radio device cannot keep a Wi-Fi connection and replay every channel simultaneously; firmware schedules based on connection state.

**Pins**

| Board | Purpose | Pin |
| --- | --- | --- |
| ESP8266 | Config button | GPIO0 (active low, internal pull-up) |
| ESP8266 | Status LED | `LED_BUILTIN` (active low) |
| ESP32-C3 | Status LED | GPIO8 |
| ESP32-C3 | Config/BOOT button | `kBootPin` (`INPUT_PULLUP`) |

> This firmware has **no external temperature/humidity/pressure sensors**; it collects Wi-Fi airspace information, and the Client can optionally replay BLE advertisements.

## API Reference

External protocols are WebSocket JSON messages, the Client's HTTP polling endpoints and the local management pages. Full fields and examples are in [`docs/API.en.md`](./docs/API.en.md).

| Interface | Direction | Notes |
| --- | --- | --- |
| `auth` | device → server | Role, token, device info and capabilities |
| `auth_result` | server → device | Boolean `success` |
| `environment_data` | Collector → server | Network list with `data_type=wifi` |
| `subscribe` | Client → server | Subscribe to a device and data types |
| `refresh` | Client → server | Request the latest snapshot |
| `device_list` | server → Client | Device ID, name, online state |
| `ping` | device → server | Application heartbeat |
| `GET /api/devices?role=collector` | Client → server | HTTP device-list fallback |
| `GET /api/latest-data?device_id=...` | Client → server | HTTP latest-data fallback |

## Configuration

Device configuration is stored in EEPROM and written through the config page:

| Field | Form name | Notes |
| --- | --- | --- |
| Wi-Fi SSID | `ssid` | Max 63 |
| Wi-Fi password | `password` | Max 63 |
| WS/WSS URL | `ws` | Full `ws://host:port/path` or `wss://...` |
| Token | `token` | Server access token |
| Device ID | `device` | Unique identifier, max 63 |
| Admin password | `password` / `newPassword` | At least 8 characters, stored as a salted digest |

The ESP32-C3 Client's server config also derives an HTTP base URL (`config.server.http`) from the WS URL for `/api/devices` and `/api/latest-data`.

> [!WARNING]
> Wi-Fi passwords, tokens, server addresses and device IDs are deployment credentials. Never put them in source, commits, serial logs or public screenshots; examples must use `<YOUR_...>` placeholders only.

## Project Structure

```text
RemoteEnv-MCU/
├─ RemoteEnvCollector/
│  ├─ ESP8266/
│  │  ├─ platformio.ini
│  │  └─ src/main/main.ino
│  └─ ESP32C3/
│     ├─ platformio.ini
│     └─ src/main/main.ino
├─ RemoteEnvClient/
│  ├─ ESP8266/
│  │  ├─ platformio.ini
│  │  ├─ src/main/main.ino
│  │  ├─ src/main/BeaconSimulator.{h,cpp}
│  │  └─ experiments/beacon_minimal/
│  └─ ESP32C3/
│     ├─ platformio.ini
│     └─ src/main/
│        ├─ main.ino
│        ├─ BeaconSimulator.{h,cpp}
│        ├─ BleAdvertiser.{h,cpp}
│        ├─ DeviceList.{h,cpp}
│        └─ PullScheduler.{h,cpp}
└─ README.md
```

## FAQ

**Q: Upload fails / no serial output.**
Close any serial monitor, Arduino IDE or other tool holding the port, re-enumerate with `pio device list`, and confirm the upload command finished successfully rather than trusting the IDE's UI state.

**Q: Collector keeps waiting for NTP.**
It has no valid time yet. Check that Wi-Fi can reach a time source; the firmware refuses to upload with a bogus `timestamp`.

**Q: Client receives no data.**
Verify the Consumer token is authorized for the device, the device is online, and `data_types` includes `wifi`; the ESP32-C3 falls back to HTTP polling after WebSocket timeouts.

**Q: Can a single radio connect and replay at the same time?**
Not across every channel. Firmware schedules by connection state; the usable range depends on the chip, SDK, channel and regulations.

**Q: What is the config AP password?**
The `kApPassword` constant defines the default. Do not use it in production or share provisioning screenshots.

**Q: Is `experiments/beacon_minimal` the main entry?**
No. It is an independent minimal experiment and not part of the default build.

## Contributing

1. Protocol changes must update Collector, Client and `docs/API.md` together;
2. Never hard-code real Wi-Fi credentials, tokens, server addresses or device IDs;
3. Before committing, at least run:

   ```powershell
   pio run -e nodemcuv2
   pio run -e esp32c3
   ```

4. Dynamic verification requires real hardware, a controlled RF environment and a test server; compiling is not integration testing.

## License

This repository **does not provide a unified LICENSE file**. Before public distribution, add a project license compatible with your dependencies and confirm the licensing of the server and libraries.
