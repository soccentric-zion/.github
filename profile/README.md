# Zion

Open-source embedded Linux platform for **AMD Xilinx Zynq UltraScale+ MPSoC**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-zion.github.io/ · **Target:** AMD Kria KV260 and KR260 (K26 SOM), Xilinx `rel-v2025.2`

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Zion-OS: getting started](https://github.com/soccentric-zion/Zion-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Zion-HAL: getting started](https://github.com/soccentric-zion/Zion-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Zion-Server: getting started](https://github.com/soccentric-zion/Zion-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Zion-PySDK: getting started](https://github.com/soccentric-zion/Zion-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Zion-Hardware-Reference-Design](https://github.com/soccentric-zion/Zion-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Zion-PySDK"] -->|gRPC| Client["Zion-Client"]
  Client["Zion-Client"] -->|gRPC results| Server["Zion-Server"]
  Dashboard["Zion-Dashboard"] -->|REST| Server["Zion-Server"]
  Client["Zion-Client"] -->|built on| HAL["Zion-HAL"]
  Configuration["Zion-Configuration"] -->|Unix socket| Instrumentation["Zion-Instrumentation"]
  Instrumentation["Zion-Instrumentation"] -->|gRPC/TLS| HQ["Zion-HQ"]
  Instrumentation["Zion-Instrumentation"] -->|Unix socket| OTAAgent["Zion-OTA-Agent"]
  APU["Zion-APU"] -->|RPMsg| RPU["Zion-RPU"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Zion-OS` builds the image through `meta-zion`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Zion-OS](https://github.com/soccentric-zion/Zion-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-zion](https://github.com/soccentric-zion/meta-zion) | Yocto layer with the Zion recipes and images. It builds APU, RPU, HAL, Client, Configuration, Instrumentation, OTA-Agent |

### On the device

| Repository | What it does |
|---|---|
| [Zion-HAL](https://github.com/soccentric-zion/Zion-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Zion-Client](https://github.com/soccentric-zion/Zion-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Zion-Configuration](https://github.com/soccentric-zion/Zion-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Zion-Instrumentation](https://github.com/soccentric-zion/Zion-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |
| [Zion-APU](https://github.com/soccentric-zion/Zion-APU) | Linux-side (Cortex-A53) daemon: heartbeat link to the RPU over RPMsg, remoteproc failover |
| [Zion-RPU](https://github.com/soccentric-zion/Zion-RPU) | FreeRTOS firmware for the Cortex-R5F cores: real-time I/O |
| [Zion-OTA-Agent](https://github.com/soccentric-zion/Zion-OTA-Agent) | On-device gRPC service that drives A/B swupdate |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Zion-Server](https://github.com/soccentric-zion/Zion-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Zion-Dashboard](https://github.com/soccentric-zion/Zion-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Zion-PySDK](https://github.com/soccentric-zion/Zion-PySDK) | Typed Python client (`zion-sdk`) for running hardware tests from your own machine |
| [Zion-HQ](https://github.com/soccentric-zion/Zion-HQ) | Fleet management: API, agent gateway and web app |
| [Zion-OTA-Desktop](https://github.com/soccentric-zion/Zion-OTA-Desktop) | Desktop app (PySide6) that flashes OTA artifacts to devices |
| [Zion-Deploy](https://github.com/soccentric-zion/Zion-Deploy) | Desktop app (macOS, Windows, Linux) that deploys an RPU firmware and APU application pair, with live logs |

### Hardware

| Repository | What it is |
|---|---|
| [Zion-Hardware-Reference-Design](https://github.com/soccentric-zion/Zion-Hardware-Reference-Design) | Kria K26 machine-vision and DAQ controller carrier with enclosure, revision A (KiCad, FreeCAD) |
| [Zion-FPGA-Reference-Design](https://github.com/soccentric-zion/Zion-FPGA-Reference-Design) | Programmable-logic design for the K26 SOM (Vivado 2025.2, SystemVerilog IP catalog) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-zion.github.io](https://github.com/soccentric-zion/soccentric-zion.github.io) | Source of the project site |

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-zion/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-zion/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-zion/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-zion/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
