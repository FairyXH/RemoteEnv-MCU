# RemoteEnv-MCU Protocol and Interface Reference

This document records the WebSocket messages, HTTP fallback endpoints and local management pages actually used by the firmware. Fields come from `main.ino` and the headers; board-specific differences are called out.

---

## 1. Transport

| Item | Notes |
| --- | --- |
| Transport | WebSocket over TCP/TLS (`ws://` / `wss://`) |
| Message format | Single-frame UTF-8 JSON text (`sendTXT`) |
| Heartbeat | Application-level `{"type":"ping"}` |
| Auth timeout | Re-authenticates if auth is not completed within the timeout |
| Reconnect | Non-blocking backoff; ESP32-C3 doubles the delay up to a cap |

---

## 2. WebSocket messages

### 2.1 `auth` (device → server)

Collector (ESP8266):

```json
{
  "type": "auth",
  "role": "collector",
  "token": "<YOUR_TOKEN>",
  "device_id": "<YOUR_DEVICE_ID>",
  "device": {
    "name": "ESP8266 WiFi Collector",
    "device_type": "esp8266",
    "capabilities": ["wifi"]
  }
}
```

Collector (ESP32-C3): `device.device_type = "esp32-c3"`, `capabilities = ["wifi", "bluetooth"]`.

Client (ESP8266):

```json
{
  "type": "auth",
  "role": "consumer",
  "token": "<YOUR_TOKEN>",
  "device": {
    "name": "ESP8266 Remote Environment Client",
    "device_type": "esp8266",
    "capabilities": ["wifi_beacon"]
  }
}
```

Client (ESP32-C3): `name = "ESP32-C3 Remote Environment Client"`, `device_type = "esp32-c3"`, `capabilities = ["wifi_beacon", "bluetooth_advertise"]`.

> Note: the ESP8266 Client's `auth` has no `device_id`; the ESP32-C3 also only carries the `device` object.

### 2.2 `auth_result` (server → device)

```json
{ "type": "auth_result", "success": true }
```

The client reads the `success` boolean; `false` triggers re-auth or a failure log.

### 2.3 `environment_data` (Collector → server)

ESP8266, `wifi` only:

```json
{
  "type": "environment_data",
  "version": 1,
  "device_id": "<YOUR_DEVICE_ID>",
  "data_type": "wifi",
  "timestamp": 1767225600000,
  "sequence": 1767225600000,
  "data": {
    "networks": [
      {
        "ssid": "Example",
        "bssid": "AA:BB:CC:DD:EE:FF",
        "rssi": -67,
        "channel": 6,
        "encryption": 4
      }
    ]
  }
}
```

- `timestamp` / `sequence` are epoch milliseconds; nothing is uploaded while time is invalid;
- `encryption` is the integer from Arduino `WiFi.encryptionType()`.

ESP32-C3 uses the same envelope with `data_type` either `"wifi"` or `"bluetooth"`.

Extra Wi-Fi `data` fields:

```json
{
  "networks": [
    {
      "ssid": "Example",
      "bssid": "AA:BB:CC:DD:EE:FF",
      "rssi": -67,
      "channel": 6,
      "frequency_mhz": 2437,
      "security": ["WPA2-PSK"],
      "hidden": false,
      "timestamp": 1767225600000
    }
  ],
  "scan_started_at": 1767225599000,
  "scan_finished_at": 1767225601000,
  "interface": "wlan0",
  "is_connected": true,
  "ip_address": "192.168.1.50",
  "gateway": "192.168.1.1",
  "dns_servers": ["192.168.1.1"]
}
```

Bluetooth `data`:

```json
{
  "devices": [
    {
      "name": "Beacon",
      "address": "AA:BB:CC:DD:EE:FF",
      "rssi": -55,
      "address_type": "unknown",
      "tx_power": -4,
      "service_uuids": ["0000180f-0000-1000-8000-00805f9b34fb"],
      "raw": "<BASE64_AD_BYTES>",
      "rawHex": "020106...",
      "rawLength": 31,
      "timestamp": 1767225600000
    }
  ],
  "scan_started_at": 1767225599000,
  "scan_finished_at": 1767225601000,
  "technology": "ble",
  "is_enabled": true
}
```

### 2.4 `data_result` (server → Collector)

ESP32-C3 reads:

```json
{ "type": "data_result", "data_type": "wifi" }
```

Used for logging only; it does not change state.

### 2.5 `subscribe` / `refresh` (Client → server)

```json
{
  "type": "subscribe",
  "device_id": "<TARGET_DEVICE_ID>",
  "data_types": ["wifi"]
}
```

```json
{
  "type": "refresh",
  "device_id": "<TARGET_DEVICE_ID>",
  "data_types": ["wifi"]
}
```

The ESP32-C3 Client adds both `"wifi"` and `"bluetooth"` to `data_types`.

### 2.6 `device_list` (server → Client)

```json
{
  "type": "device_list",
  "devices": [
    { "device_id": "dev-1", "name": "Collector A", "online": true }
  ]
}
```

The client reads only `device_id`, `name` and `online`, ordering online devices first.

### 2.7 `environment_data` (server → Client)

The envelope matches 2.3; the client reads `data.device_id` and `data.data_type`:

- `wifi`: reads `ssid` / `bssid` / `rssi` / `channel` / `encryption` from `data.networks[]`;
- `bluetooth` (ESP32-C3): reads `name` / `address` / `rssi` / `tx_power` / `service_uuids` / `rawHex` / `raw` from `data.devices[]`.

### 2.8 `ping`

```json
{ "type": "ping" }
```

Sent periodically; the ESP32-C3 also replies with `{"type":"ping"}` when it receives a server `ping`.

---

## 3. Client HTTP fallback endpoints

The ESP32-C3 Client polls over HTTP when WebSocket frames time out. Requests carry `X-Admin-Token: <YOUR_TOKEN>`, time out after 8 seconds and cap the body at about 32 KB.

| Endpoint | Method | Notes |
| --- | --- | --- |
| `<http_base>/api/devices?role=collector` | GET | Fetch collector devices |
| `<http_base>/api/latest-data?device_id=<id>` | GET | Fetch the latest data envelope for a device |

`http_base` is derived from the WS URL: same scheme as `http://` or `https://`, preserving host:port and path.

---

## 4. Local management pages (HTTP)

All pages are served by the on-board `WebServer`; the config AP address is usually `http://192.168.4.1/` (check the serial log).

| Path | Method | Auth | Notes |
| --- | --- | --- | --- |
| `/` | GET | yes | Config page (shared entry) |
| `/config` | GET | yes | Config page |
| `/login` | GET/POST | no | Admin password login |
| `/setup-password` | GET/POST | no | First-boot admin password |
| `/logout` | POST | yes | Log out |
| `/save` | POST | yes | Save configuration |
| `/panel` | GET | yes | Runtime panel |
| `/devices` | GET | yes | Device selection (Client) |
| `/select` | POST | yes | Select a device (Client) |
| `/page` | POST | yes | Device list pagination (ESP32-C3 Client) |
| `/connect` | POST | yes | Connection test (ESP32-C3 Client) |
| `/data-test` | POST | yes | Data test (ESP32-C3 Client) |

Session:

```text
Set-Cookie: REMOTENV_SESSION=<token>; Max-Age=1800; HttpOnly; SameSite=Strict; Path=/
```

### Form fields

| Field | Notes |
| --- | --- |
| `ssid` | Wi-Fi SSID, max 63 |
| `password` | Wi-Fi password, max 63 |
| `ws` | WS/WSS URL, max 159 |
| `token` | Server token, max 159 |
| `device` | Device ID, max 63 |
| `newPassword` / `confirmPassword` | Change admin password; empty means unchanged |

### Config AP

- SSID: `RemoteEnv-Setup-<ChipID>` (ChipID in hex);
- Password: the `kApPassword` source constant (the default must not be used in production);
- Entered when there is no config or on a long press of the config button; config mode exits after 5 minutes of inactivity.
