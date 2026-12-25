# DMA with IPEM S3-AI

[DMA Basics](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode) · [DMA Examples and Testing](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Examples) · [S3 DMA firmware and PC tools](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/)

DMA means Direct Memory Access. The ATM90E36A on the IPEM S3-AI uses DMA mode to send raw voltage/current samples over SPI, with the metering IC acting as master. This is different from ordinary ESPHome meter polling, where the ESP32 asks for calculated RMS, power and energy registers.

## Where the firmware lives

**The IPEM S3-AI repository is the home for all DMA firmware.** Its [`Code/DMA/`](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/) folder groups the Arduino-framework PlatformIO example, ESPHome variants, shared meter driver, PC tools and documentation. This repository cross-references that source instead of maintaining a second firmware copy.

The [ESPHome examples](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/ESPHome/) cover normal registers, fixed passive DMA and GPIO-controlled switching. A custom receive component is needed; the ordinary ATM register component cannot keep polling the same interface while the ATM is transmitting as master.

## Hardware setup comes first

1. **Disconnect all power** before moving jumpers.
2. Set **PM0 and PM1 High / Normal mode** using the bottom pairs, pins 1-2 on both. PM pin 1 is at the bottom. See the [PM setup graphic](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode#getting-going-power-mode-first-then-jp9).
3. For GPIO42-controlled switching, **remove JP9 completely**, leaving its three pins open. The [JP9 visual guide](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode#jp9-interface-mode-selection--visual-guide) shows each interface mode.
4. Check the selected setup before reconnecting power. Do not drive GPIO42 against a fitted shunt.

The [ESPHome preparation guide](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/ESPHome/) explains which YAML matches each jumper setup and what to validate before uploading.

## What Home Assistant can display

Home Assistant is useful for status, register readings, capture buttons and diagnostic rates. The included dashboard is a starting point. It is not an 8 kHz raw-waveform recorder: use the S3 PC tools to retain and plot individual samples. Raw counts need calibration before being reported as volts or amps, and DMA alone does not identify appliances.

## Validation status

The Arduino/PlatformIO switchable example was physically tested with voltage sensing connected and the CT load off. Register R/W/restore, SPI speed checks, selected DMA formats and a serial waveform preview passed. Physical testing corrected the receive input to GPIO5 and found a tight-frame receiver timing limitation; see [measured output and supported formats](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Examples).

A further [CT1 load and rectifier-feed comparison](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons) records two additional Arduino captures. The observed voltage-waveform change is documented without assigning a confirmed cause.

**ESPHome hardware validation remains pending.** Earlier handover builds compiled, but the corrected shared core and integration have not yet been retested on the board under ESPHome. Check the YAML, configure network/API/OTA authentication for your installation, and flash one firmware at a time.

Start with the tested S3 bench example before adding Home Assistant control. Further integration examples will be added here as they are validated.
