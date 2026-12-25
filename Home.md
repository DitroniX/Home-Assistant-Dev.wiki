# DitroniX Home Assistant and ESPHome

<!-- ditronix-project-overview -->
Connect supported DitroniX boards to Home Assistant using board-specific ESPHome examples for readings, device status and controls.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/home-assistant/Creating-Your-First-Device-in-Home-Assistant---ESPHome) · [YAML examples](https://docs.ditronix.net/code/Home-Assistant-Dev/YAML%20Examples/) · [Components](https://docs.ditronix.net/code/Home-Assistant-Dev/components/) · [Project updates](https://docs.ditronix.net/projects/home-assistant/Updates) · [Discussions](https://github.com/DitroniX/Home-Assistant-Dev/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Project at a glance

| What it offers | Details |
| --- | --- |
| Configurations | Choose the YAML example for your exact board and hardware revision. |
| Components | Use built-in ESPHome components or the external components required by that example. |
| Setup | Review pins, calibration and credentials before validation and installation. |
| Applications | Dashboards, history, notifications and installation-specific automations. |
<!-- /ditronix-project-at-a-glance -->

Use this guide to connect supported DitroniX boards to Home Assistant, see readings on a dashboard and build automations around the entities the board exposes.



[Home Assistant brochure](https://ditronix.github.io/projects/home-assistant/brochure/) · [ESPHome code catalogue](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/)

## Choose an integration

| Project | Example and documentation |
| --- | --- |
| WREN C5 | [ESPHome YAML and setup notes](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/WREN%20C5/) · [WREN Home Assistant and ESPHome guide](https://ditronix.github.io/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation/Home-Assistant-and-ESPHome.html) |
| IPEM SIX | [Six-channel, single-phase example and setup notes](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/) · [IPEM SIX documentation](https://ditronix.github.io/projects/ipem-six/) |
| EPEM ATM90E36 | [EPEM example](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/EPEM%20ATM90E36/) · [External metering component](https://ditronix.github.io/code/Home-Assistant-Dev/components/ATM90E36/) |
| IBEM C3 | [Development examples](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/IBEM%20C3/) |
| TCA6408A | [GPIO expander examples](https://ditronix.github.io/code/Home-Assistant-Dev/YAML%20Examples/TCA6408A/) |

## DMA with IPEM S3-AI

[DMA overview and ESPHome context](DMA-with-IPEM-S3-AI) · [S3 firmware and working examples](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/DMA)

## Get started

- [[Create your first device|Creating-Your-First-Device-in-Home-Assistant---ESPHome]]
- [[ESP32-C5 setup notes|Adding--an-ESP32-C5-into-ESPHome]]
- [[Choose an ESPHome YAML example|YAML-Example]]

Use the example for the board and hardware revision you have. Configure your own credentials, validate the YAML in ESPHome and test the board before relying on automated control.
