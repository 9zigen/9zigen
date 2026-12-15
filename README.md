### Hi, I'm Alexey 👋

I build hardware and the software that runs it, from the sensor on the board to the server
it reports to. I started with STM32 and nRF52, went on to ESP32 LED drivers, Zigbee relays
and soil, pH and EC sensors, and these days I write Go servers and web dashboards for the
devices and networks I run myself.

My open-source tools live at **[packetyard](https://github.com/packetyard)**: small,
self-hosted tools for running your own network and the devices on it.

| | |
| --- | --- |
| **[wgdash](https://github.com/packetyard/wgdash)** | Turn a VPS into a WireGuard server you run from your browser: peers with QR codes, separate networks, site-to-site LANs, public IP passthrough and MikroTik setup scripts. One Go binary, no database. |
| **[iot-manager](https://github.com/packetyard/iot-manager)** | Firmware updates, provisioning, telemetry and remote commands for IoT fleets. A Go server with device clients for [Zephyr](https://github.com/packetyard/iot-manager-zephyr) and [ESP-IDF](https://github.com/packetyard/iot-manager-esp-idf), over Wi-Fi, Thread or LoRaWAN. |
| **Coming next** | A tool built on [Reticulum](https://reticulum.network) for off-grid mesh networks. |

#### Hardware and firmware

- [esp32-universal-led-driver](https://github.com/9zigen/esp32-universal-led-driver): firmware for ESP32 PWM LED drivers
- [esp8266-a6211-led-driver](https://github.com/9zigen/esp8266-a6211-led-driver): a multichannel LED driver up to 48 V
- [nrf54-zigbee-ph-sensor](https://github.com/9zigen/nrf54-zigbee-ph-sensor), [nRF52_SoilSensor](https://github.com/9zigen/nRF52_SoilSensor), [nRF52_EcSensor](https://github.com/9zigen/nRF52_EcSensor): low-power sensors
- [zigbee-4ch-relay-board](https://github.com/9zigen/zigbee-4ch-relay-board): a Zigbee relay board

#### What I work with

C on Zephyr, ESP-IDF and nRF · Go · TypeScript and React · WireGuard, nftables, MikroTik ·
Zigbee, Thread, LoRaWAN, Reticulum

If you use one of my tools, I'd like to hear how. Open an issue or start a discussion in its
repository.
