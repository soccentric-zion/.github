# Zion

Open-source embedded Linux platform for **AMD Xilinx Zynq UltraScale+ MPSoC** boards (Kria KV260 / KR260), built with Xilinx `rel-v2025.2`. From [SOCCENTRIC](https://github.com/Soccentric).

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

| Repository | Purpose |
|---|---|
| [Zion-OS](https://github.com/soccentric-zion/Zion-OS) | Yocto/kas image build |
| [meta-zion](https://github.com/soccentric-zion/meta-zion) | Yocto layer for the board |
| [Zion-HAL](https://github.com/soccentric-zion/Zion-HAL) | Hardware abstraction layer (C++17) |
| [Zion-Client](https://github.com/soccentric-zion/Zion-Client) | On-device daemon that runs hardware verification workloads (C++17) |
| [Zion-Server](https://github.com/soccentric-zion/Zion-Server) | Central orchestration and data-collection backend (C++, PostgreSQL) |
| [Zion-Configuration](https://github.com/soccentric-zion/Zion-Configuration) | On-device configuration service |
| [Zion-Dashboard](https://github.com/soccentric-zion/Zion-Dashboard) | Operator web console |
| [Zion-PySDK](https://github.com/soccentric-zion/Zion-PySDK) | Python SDK |
| [Zion-Instrumentation](https://github.com/soccentric-zion/Zion-Instrumentation) | On-device management and observability |
| [Zion-HQ](https://github.com/soccentric-zion/Zion-HQ) | Cloud fleet management |
| [Zion-APU](https://github.com/soccentric-zion/Zion-APU) | Linux-side (Cortex-A53) APU–RPU communication daemon |
| [Zion-RPU](https://github.com/soccentric-zion/Zion-RPU) | FreeRTOS firmware for the Cortex-R5F cores |
| [Zion-OTA-Agent](https://github.com/soccentric-zion/Zion-OTA-Agent) | On-device A/B OTA service |
| [Zion-OTA-Desktop](https://github.com/soccentric-zion/Zion-OTA-Desktop) | Desktop app that flashes OTA artifacts to devices |
| [Zion-Deploy](https://github.com/soccentric-zion/Zion-Deploy) | Desktop app that deploys RPU firmware and APU applications to a board |
| [Zion-Hardware-Reference-Design](https://github.com/soccentric-zion/Zion-Hardware-Reference-Design) | Board reference design: KiCad board, enclosure, pin map, bring-up docs |
| [Zion-FPGA-Reference-Design](https://github.com/soccentric-zion/Zion-FPGA-Reference-Design) | Programmable-logic reference design for the K26 SOM (Vivado 2025.2) |
| [soccentric-zion.github.io](https://github.com/soccentric-zion/soccentric-zion.github.io) | Project website |

Contributions go to the `master` branch. Before your first contribution, please accept the shared [Contributor License Agreement](https://github.com/soccentric-zion/.github/blob/master/CLA.md).
