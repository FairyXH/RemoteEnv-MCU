<div align="center">
<h1>RemoteEnv-MCU</h1>
<p>面向 ESP8266 / ESP32-C3 的物联网环境采集与远程回放固件（Collector + Client）</p>
<img alt="PlatformIO" src="https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white"> <img alt="ESP8266" src="https://img.shields.io/badge/ESP8266-NodeMCU%20v2-E7352C"> <img alt="ESP32" src="https://img.shields.io/badge/ESP32--C3-DevKitM--1-E7352C"> <img alt="WebSocket" src="https://img.shields.io/badge/Transport-WS%20%2F%20WSS-2E7D32"> <img alt="License" src="https://img.shields.io/badge/License-Not%20Provided-lightgrey">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

**RemoteEnv-MCU** 把「采集端（Collector）」与「回放端（Client）」放在同一仓库，用于设备联调、协议验证、物联网数据采集与受控环境回放：

- **Collector**：连接 Wi-Fi 与 WS/WSS 服务端，周期扫描本地 Wi-Fi 空口，把 SSID / BSSID / RSSI / 信道 / 加密类型上传到 RemoteEnvServer；
- **Client**：以 Consumer 角色连接同一服务端，拉取设备列表、订阅指定设备的 `wifi` 快照，并在本地通过 Wi-Fi Beacon 或 BLE 广播进行回放；
- **设备管理**：首次启动或长按 GPIO0 进入配置 AP，通过受登录保护的本地页面配置 Wi-Fi、服务端、Token、设备 ID 与管理密码。

当前仓库同时提供 **ESP8266** 与 **ESP32-C3** 两套固件；ESP32-C3 Client 额外支持 BLE 广播回放。

> [!WARNING]
> 固件会主动扫描周边 Wi-Fi 并（在 Client 侧）模拟 Beacon/BLE 广播。无线电发射、信道占用与数据回放必须遵守设备所在地的无线电管理与实验环境规定。请仅在你拥有或获得明确授权的设备、网络与服务端上使用。

## 特性

| 模块 | 能力 |
| --- | --- |
| Collector | Wi-Fi 扫描与结构化上传（`environment_data`） |
| Collector | WS/WSS 认证、应用层心跳、断线重连 |
| Collector | NTP 时间校准，时间无效时暂缓上传 |
| Client | Consumer 认证、`device_list` 解析、在线设备置顶 |
| Client | `subscribe` / `refresh` 订阅，断线后自动恢复 |
| Client | Wi-Fi Beacon 回放（25ms 间隔，按信道驻留） |
| Client | ESP32-C3 额外支持 BLE 广播回放（原始 AD 字节） |
| 设备管理 | 配置 AP `RemoteEnv-Setup-<ChipID>`，首次设置管理密码 |
| 安全 | 管理页 Cookie 会话（30 分钟）、HttpOnly、SameSite=Strict |
| 运维 | 串口 115200 日志、`/panel` 运行面板、LED 状态 |
| 兼容 | ESP8266 `nodemcuv2`；ESP32-C3 `esp32-c3-devkitm-1` |

## 环境要求

| 项 | 要求 |
| --- | --- |
| 开发板 | ESP8266 NodeMCU v2 / ESP-12E；或 ESP32-C3-DevKitM-1 |
| 连接 | USB 数据线 + USB-UART 驱动 |
| 工具链 | VS Code + PlatformIO（推荐）；或 Arduino IDE / Arduino CLI |
| 依赖库 | `links2004/WebSockets ^2.4.1`、`bblanchon/ArduinoJson ^7.4.2`；ESP32-C3 另需 `h2zero/NimBLE-Arduino ^2.3.6` |
| 服务端 | 一个可访问的 RemoteEnvServer 实例与测试 Token |
| 主机 | Windows / Linux / macOS |

串口监视速率固定 `115200`。

## 安装

<details>
<summary>PlatformIO（推荐）</summary>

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

PlatformIO 会依据 `platformio.ini` 自动安装平台与库。构建产物位于 `.pio/build/<env>/`。

</details>

<details>
<summary>Arduino CLI</summary>

```powershell
# 在包含 src/main 的项目目录执行
arduino-cli compile --fqbn esp8266:esp8266:nodemcuv2 src/main
# ESP32-C3
arduino-cli compile --fqbn esp32:esp32:esp32c3 src/main
```

需要预先安装 `WebSockets`、`ArduinoJson`（ESP32-C3 还需 `NimBLE-Arduino`）。

</details>

## 快速开始

```powershell
# 1. 查看串口
pio device list

# 2. 烧录（COMx 替换为实际端口）
cd RemoteEnvCollector\ESP8266
pio run -e nodemcuv2 -t upload --upload-port COMx

# 3. 串口日志
pio device monitor --port COMx --baud 115200
```

1. 烧录后设备在无配置时启动配置 AP `RemoteEnv-Setup-<ChipID>`；
2. 连接该 AP，访问串口日志中提示的 `http://<AP_IP>/`；
3. 首次进入设置管理密码（至少 8 位），再填写 Wi-Fi、WS/WSS 地址、Token、设备 ID；
4. 保存后设备重启并连接服务端；
5. 在 `/panel` 查看连接、认证与上传状态。

> [!WARNING]
> 配置 AP 使用源码中的固定默认密码（常量 `kApPassword`）。首次配置完成后请设置强管理密码，并在可信环境中完成配网，避免在公共场所暴露配置 AP。

## 使用说明

### Collector

- 认证消息：`type=auth`、`role=collector`、`token`、`device_id`，`device.capabilities=["wifi"]`；
- 认证成功后周期性发送 `environment_data`；
- 发送前要求 NTP 时间有效（`timestamp` 为 epoch 毫秒），否则记录「等待北京时间 NTP 同步」并跳过；
- 每次扫描调用 `WiFi.scanNetworks(false, true)`，发送后 `scanDelete()` 释放内存；
- 心跳：认证后定时发送 `{"type":"ping"}`；
- LED：连接并认证成功后短闪。

### Client

- 认证消息：`role=consumer`，`device.capabilities=["wifi_beacon"]`（ESP32-C3 另有 `bluetooth_advertise`）；
- 收到 `device_list` 后解析 `device_id` / `name` / `online`，在线设备排在前面；
- 选择设备后发送 `subscribe`（`data_types=["wifi"]`）；
- 收到 `environment_data` 后按 `data.device_id` 匹配设备并更新快照；
- ESP8266 使用 `BeaconSimulator` 发送 Wi-Fi Beacon；ESP32-C3 使用 `BeaconSimulator` + `BleAdvertiser`；
- 数据源页面在 WebSocket 帧超时后回退到 HTTP 轮询 `/api/devices` 与 `/api/latest-data`。

### 本地管理页面

| 路径 | 方法 | 说明 |
| --- | --- | --- |
| `/`、`/config` | GET | 配置页（需登录） |
| `/login` | GET/POST | 管理密码登录 |
| `/setup-password` | GET/POST | 首次设置管理密码 |
| `/logout` | POST | 退出登录 |
| `/save` | POST | 保存 Wi-Fi / 服务端 / Token / 设备 ID |
| `/panel` | GET | 运行状态面板 |
| `/devices` | GET | 设备选择（Client） |
| `/select` | POST | 选择订阅设备（Client） |
| `/page` | POST | 设备列表翻页（ESP32-C3 Client） |
| `/connect` | POST | 连接测试（ESP32-C3 Client） |
| `/data-test` | POST | 数据测试（ESP32-C3 Client） |

会话 Cookie 名为 `REMOTENV_SESSION`，`Max-Age=1800`、`HttpOnly`、`SameSite=Strict`、`Path=/`。

## 工作原理

```mermaid
graph TD
    A[Collector 固件] -->|auth role=collector| B[RemoteEnvServer]
    A -->|environment_data wifi| B
    C[Client 固件] -->|auth role=consumer| B
    C -->|subscribe / refresh| B
    B -->|device_list| C
    B -->|environment_data| C
    C --> D[BeaconSimulator Wi-Fi Beacon]
    C --> E[BleAdvertiser BLE 广播 ESP32-C3]
    A --> F[WiFi.scanNetworks]
    C --> G[本地管理页 Cookie 会话]
```

> 数据流示意（experimental），以各 `main.ino` 与头文件为准。

**Collector 状态机**

1. 上电读取 EEPROM 配置（magic `0x52454332`）；
2. 无配置或长按 GPIO0 → 启动配置 AP 与 HTTP 服务；
3. 有配置 → 连接 Wi-Fi → 建立 WebSocket → 发送 `auth`；
4. 收到 `auth_result.success=true` → 周期扫描并上传；
5. 断线 → 非阻塞重连；认证超时 → 重新认证。

**Client 回放**

- `BeaconSimulator` 以 25ms 间隔轮播网络，按信道驻留后切换；
- ESP32-C3 的 `BleAdvertiser` 以 25ms 间隔轮播 BLE 设备，重建广播包并保留原始 AD 字节；
- 单射频设备无法同时维持 Wi-Fi 连接与所有信道回放，调度由固件根据连接状态处理。

**引脚**

| 板卡 | 用途 | 引脚 |
| --- | --- | --- |
| ESP8266 | 配置按键 | GPIO0（低有效，内部上拉） |
| ESP8266 | 状态 LED | `LED_BUILTIN`（低电平点亮） |
| ESP32-C3 | 状态 LED | GPIO8 |
| ESP32-C3 | 配置/BOOT 按键 | `kBootPin`（`INPUT_PULLUP`） |

> 本固件**没有外接温湿度/气压等传感器**；采集对象是 Wi-Fi 空口信息，Client 侧可选回放 BLE 广播。

## API 参考

对外协议包括 WebSocket JSON 消息、Client 的 HTTP 轮询端点与设备本地管理页。完整字段与示例见 [`docs/API.md`](./docs/API.md)。

| 接口 | 方向 | 说明 |
| --- | --- | --- |
| `auth` | 设备 → 服务端 | 角色、Token、设备信息与能力 |
| `auth_result` | 服务端 → 设备 | `success` 布尔 |
| `environment_data` | Collector → 服务端 | `data_type=wifi` 的网络列表 |
| `subscribe` | Client → 服务端 | 订阅设备与数据类型 |
| `refresh` | Client → 服务端 | 请求最新快照 |
| `device_list` | 服务端 → Client | 设备 ID、名称、在线状态 |
| `ping` | 设备 → 服务端 | 应用层心跳 |
| `GET /api/devices?role=collector` | Client → 服务端 | HTTP 设备列表回退 |
| `GET /api/latest-data?device_id=...` | Client → 服务端 | HTTP 最新数据回退 |

## 配置

设备配置保存在 EEPROM，通过配置页写入：

| 字段 | 表单名 | 说明 |
| --- | --- | --- |
| Wi-Fi SSID | `ssid` | 最大 63 |
| Wi-Fi 密码 | `password` | 最大 63 |
| WS/WSS 地址 | `ws` | 完整 `ws://host:port/path` 或 `wss://...` |
| Token | `token` | 服务端访问令牌 |
| 设备 ID | `device` | 唯一标识，最大 63 |
| 管理密码 | `password` / `newPassword` | 至少 8 位，保存为加盐摘要 |

ESP32-C3 Client 的服务端配置还包含从 WS 地址推导的 HTTP Base URL（`config.server.http`），用于 `/api/devices` 与 `/api/latest-data`。

> [!WARNING]
> Wi-Fi 密码、Token、服务端地址与设备 ID 都属于部署凭据。不要写入源码、提交记录、串口日志或公开截图；示例配置只应使用 `<YOUR_...>` 占位符。

## 项目结构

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

## 常见问题

**Q：上传失败 / 串口无输出？**
先关闭占用串口的监视器、Arduino IDE 或其他工具，重新 `pio device list` 枚举端口；确认上传命令成功结束，而不是只看 IDE 界面状态。

**Q：Collector 一直提示等待 NTP？**
设备尚未取得有效时间，检查 Wi-Fi 是否能访问时间源；时间无效时固件不会上传，避免错误 `timestamp`。

**Q：Client 收不到数据？**
确认 Consumer Token 有该设备的授权、设备在线、`data_types` 包含 `wifi`；ESP32-C3 会在 WebSocket 超时后回退 HTTP 轮询。

**Q：单射频能同时连接和回放吗？**
不能覆盖所有信道。固件按当前连接状态调度；实际范围受芯片、SDK、信道与法规限制。

**Q：配置 AP 密码是什么？**
源码常量 `kApPassword` 定义了默认值。不要把该值用于生产，也不要公开分享配网截图。

**Q：`experiments/beacon_minimal` 是主入口吗？**
不是。它是独立最小化实验工程，不属于默认构建入口。

## 贡献

1. 协议字段变更需同时更新 Collector、Client 与 `docs/API.md`；
2. 不要在源码中硬编码真实 Wi-Fi、Token、服务端地址或设备 ID；
3. 提交前至少完成：

   ```powershell
   pio run -e nodemcuv2
   pio run -e esp32c3
   ```

4. 动态验证需在真实硬件、受控无线环境与测试服务端上完成；编译通过不等于联调通过。

## 许可证

本仓库**未提供统一 LICENSE 文件**。对外发布前请补充与依赖许可证兼容的项目许可证，并确认服务端与相关库的授权范围。
