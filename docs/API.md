# RemoteEnv-MCU 协议与接口参考

本文件记录固件实际使用的 WebSocket 消息、HTTP 回退端点与本地管理页。字段均取自 `main.ino` 与头文件；不同开发板存在字段差异，已分别标注。

---

## 1. 传输层

| 项 | 说明 |
| --- | --- |
| 传输 | WebSocket over TCP/TLS（`ws://` / `wss://`） |
| 消息格式 | 单帧 UTF-8 JSON 文本（`sendTXT`） |
| 心跳 | 应用层 `{"type":"ping"}` |
| 认证超时 | 连接后未在超时内完成认证会重新认证 |
| 重连 | 非阻塞退避重连，ESP32-C3 退避倍增有上限 |

---

## 2. WebSocket 消息

### 2.1 `auth`（设备 → 服务端）

Collector（ESP8266）：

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

Collector（ESP32-C3）：`device.device_type = "esp32-c3"`，`capabilities = ["wifi", "bluetooth"]`。

Client（ESP8266）：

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

Client（ESP32-C3）：`name = "ESP32-C3 Remote Environment Client"`，`device_type = "esp32-c3"`，`capabilities = ["wifi_beacon", "bluetooth_advertise"]`。

> 注意：ESP8266 Client 的 `auth` 不含 `device_id`；ESP32-C3 同样只带 `device` 对象。

### 2.2 `auth_result`（服务端 → 设备）

```json
{ "type": "auth_result", "success": true }
```

客户端读取 `success` 布尔值；`false` 会重新认证或提示失败。

### 2.3 `environment_data`（Collector → 服务端）

ESP8266 仅 `wifi`：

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

- `timestamp` / `sequence` 为 epoch 毫秒；时间无效时不上传；
- `encryption` 为 Arduino `WiFi.encryptionType()` 的整数值。

ESP32-C3 使用同一信封，`data_type` 可为 `"wifi"` 或 `"bluetooth"`。

Wi-Fi `data` 额外字段：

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

蓝牙 `data`：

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

### 2.4 `data_result`（服务端 → Collector）

ESP32-C3 读取：

```json
{ "type": "data_result", "data_type": "wifi" }
```

仅用于日志确认，不改变状态。

### 2.5 `subscribe` / `refresh`（Client → 服务端）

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

ESP32-C3 Client 在 `data_types` 中同时加入 `"wifi"` 与 `"bluetooth"`。

### 2.6 `device_list`（服务端 → Client）

```json
{
  "type": "device_list",
  "devices": [
    { "device_id": "dev-1", "name": "Collector A", "online": true }
  ]
}
```

Client 只读取 `device_id`、`name`、`online`，在线设备排在前面。

### 2.7 `environment_data`（服务端 → Client）

与 2.3 的信封一致；Client 读取 `data.device_id` 与 `data.data_type`：

- `wifi`：读取 `data.networks[]` 的 `ssid` / `bssid` / `rssi` / `channel` / `encryption`；
- `bluetooth`（ESP32-C3）：读取 `data.devices[]` 的 `name` / `address` / `rssi` / `tx_power` / `service_uuids` / `rawHex` / `raw`。

### 2.8 `ping`

```json
{ "type": "ping" }
```

设备周期性发送；ESP32-C3 收到服务端 `ping` 时也会回 `{"type":"ping"}`。

---

## 3. Client HTTP 回退端点

ESP32-C3 Client 在 WebSocket 帧超时后使用 HTTP 轮询，请求头 `X-Admin-Token: <YOUR_TOKEN>`，超时 8 秒，响应体上限约 32 KB。

| 端点 | 方法 | 说明 |
| --- | --- | --- |
| `<http_base>/api/devices?role=collector` | GET | 获取采集器设备列表 |
| `<http_base>/api/latest-data?device_id=<id>` | GET | 获取指定设备最新数据信封 |

`http_base` 由 WS URL 推导：同 scheme 的 `http://` 或 `https://`，保留 host:port 与 path。

---

## 4. 本地管理页（HTTP）

所有页面由板载 `WebServer` 提供，配置 AP 地址通常为 `http://192.168.4.1/`（以串口日志为准）。

| 路径 | 方法 | 认证 | 说明 |
| --- | --- | --- | --- |
| `/` | GET | 是 | 配置页（Client 与 Collector 共用入口） |
| `/config` | GET | 是 | 配置页 |
| `/login` | GET/POST | 否 | 管理密码登录 |
| `/setup-password` | GET/POST | 否 | 首次设置管理密码 |
| `/logout` | POST | 是 | 退出登录 |
| `/save` | POST | 是 | 保存配置 |
| `/panel` | GET | 是 | 运行面板 |
| `/devices` | GET | 是 | 设备选择（Client） |
| `/select` | POST | 是 | 选择设备（Client） |
| `/page` | POST | 是 | 设备列表翻页（ESP32-C3 Client） |
| `/connect` | POST | 是 | 连接测试（ESP32-C3 Client） |
| `/data-test` | POST | 是 | 数据测试（ESP32-C3 Client） |

会话：

```text
Set-Cookie: REMOTENV_SESSION=<token>; Max-Age=1800; HttpOnly; SameSite=Strict; Path=/
```

### 表单字段

| 字段 | 说明 |
| --- | --- |
| `ssid` | Wi-Fi SSID，最大 63 |
| `password` | Wi-Fi 密码，最大 63 |
| `ws` | WS/WSS 地址，最大 159 |
| `token` | 服务端 Token，最大 159 |
| `device` | 设备 ID，最大 63 |
| `newPassword` / `confirmPassword` | 修改管理密码，可留空 |

### 配置 AP

- SSID：`RemoteEnv-Setup-<ChipID>`（ChipID 为十六进制）；
- 密码：源码常量 `kApPassword`（默认值不应生产使用）；
- 无配置或长按配置键时进入；配置模式 5 分钟无操作会退出。
