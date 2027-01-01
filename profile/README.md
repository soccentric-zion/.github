# Zion

Open-source embedded Linux platform for **AMD Zynq UltraScale+ (Kria KV260 and KR260)**, from [SOCCENTRIC](https://github.com/Soccentric).

Zion-OS builds the device image from meta-zion. On the device, Zion-Client uses Zion-HAL to check the hardware and reports to Zion-Server, which Zion-Dashboard displays. Zion-Configuration and Zion-Instrumentation manage the device, and Zion-HQ manages a fleet.

Start with [Zion-OS](https://github.com/soccentric-zion/Zion-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-zion.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Zion-OS](https://github.com/soccentric-zion/Zion-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-zion](https://github.com/soccentric-zion/meta-zion) | Yocto layer with the image recipes and board configuration |
| [Zion-HAL](https://github.com/soccentric-zion/Zion-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Zion-Client](https://github.com/soccentric-zion/Zion-Client) | On-device client that runs hardware checks (C++) |
| [Zion-Server](https://github.com/soccentric-zion/Zion-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Zion-Dashboard](https://github.com/soccentric-zion/Zion-Dashboard) | Web console for the server |
| [Zion-PySDK](https://github.com/soccentric-zion/Zion-PySDK) | Python SDK for the client |
| [Zion-Configuration](https://github.com/soccentric-zion/Zion-Configuration) | WebConfig, the on-device configuration service |
| [Zion-Instrumentation](https://github.com/soccentric-zion/Zion-Instrumentation) | On-device management and observability services |
| [Zion-HQ](https://github.com/soccentric-zion/Zion-HQ) | Fleet management |
| [Zion-Hardware-Reference-Design](https://github.com/soccentric-zion/Zion-Hardware-Reference-Design) | Reference board and enclosure |
| [Zion-FPGA-Reference-Design](https://github.com/soccentric-zion/Zion-FPGA-Reference-Design) | Programmable-logic design for the K26 module (Vivado) |
| [Zion-APU](https://github.com/soccentric-zion/Zion-APU) | Linux daemon for the link to the real-time cores |
| [Zion-RPU](https://github.com/soccentric-zion/Zion-RPU) | FreeRTOS firmware for the Cortex-R5F cores |
| [Zion-OTA-Agent](https://github.com/soccentric-zion/Zion-OTA-Agent) | On-device update service |
| [Zion-OTA-Desktop](https://github.com/soccentric-zion/Zion-OTA-Desktop) | Desktop app that installs update packages |
| [Zion-Deploy](https://github.com/soccentric-zion/Zion-Deploy) | Desktop app that deploys RPU firmware and the APU app |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-zion/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-zion/.github/blob/master/SECURITY.md), not in a public issue.
