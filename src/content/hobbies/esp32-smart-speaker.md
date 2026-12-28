---
title: "SmartSpeaker"
github: "https://github.com/Stashchenko/esp32-smart-speaker"
---

# 🔊 SmartSpeaker

An ESPHome-based smart speaker powered by the **ESP32-S3**, using an external PCM5102A I²S DAC and [Sendspin](https://github.com/Sendspin) for network audio streaming.

The device integrates with Home Assistant through ESPHome and provides high-quality stereo audio playback over Wi-Fi.

![Home Assistant Example](https://raw.githubusercontent.com/Stashchenko/esp32-smart-speaker/master/ha_example.png)

## ✨ Features

- **ESP32-S3:** Based on the Generic ESP32-S3 DevKitC-1.
- **PCM5102A DAC:** External I²S audio DAC for stereo audio output.
- **Sendspin integration:** Network-based audio streaming.
- **High-quality audio:** 48 kHz, 16-bit stereo playback.
- **FLAC support:** Lossless audio streaming.
- **Wi-Fi diagnostics:** Signal strength monitoring in Home Assistant.
- **Automatic volume:** Sets the speaker volume to 7% after boot.
- **OTA updates:** Wireless firmware updates through ESPHome.
- **Fallback hotspot:** Creates a Wi-Fi access point when the configured network is unavailable.
- **PSRAM support:** Uses external octal PSRAM for audio processing and buffering.

## 🛠️ Hardware

| Component | Description |
|---|---|
| Microcontroller | ESP32-S3 DevKitC-1 |
| Flash | 16 MB |
| PSRAM | Octal, 80 MHz |
| Audio DAC | PCM5102A |
| Audio interface | I²S |
| Connectivity | Wi-Fi 2.4 GHz |


| Component | Image |
|----------|--------|
| ESP32-S3 | <img src="https://raw.githubusercontent.com/Stashchenko/esp32-smart-speaker/master/esp32.jpg" width="300"> |
| PCM5102 | <img src="https://raw.githubusercontent.com/Stashchenko/esp32-smart-speaker/master/PCM5102.jpg" width="300"> |

## 🔌 Wiring

### ESP32-S3 → PCM5102A

| ESP32-S3 GPIO | PCM5102A Pin | Function |
|---|---|---|
| GPIO21 | LRCK / LCK | Left-right clock |
| GPIO5 | BCK / BCLK | Bit clock |
| GPIO19 | DIN | Audio data |

**Audio configuration:**

- Sample rate: 48,000 Hz
- Bit depth: 16-bit
- Channels: Stereo
- I²S mode: Primary
- Buffer duration: 500 ms

Make sure the PCM5102A is powered according to its module specifications and that the DAC and ESP32 share a common ground.

## ⚙️ Software configuration

This project uses:

- [ESPHome](https://esphome.io/)
- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [Sendspin](https://github.com/Sendspin)
- Home Assistant

### ESP32 configuration

The firmware targets the `esp32-s3-devkitc-1` board with:

- 16 MB flash memory
- MXIC flash chip
- DIO flash mode
- Octal PSRAM at 80 MHz
- ESP-IDF framework

### Audio pipeline

The audio pipeline consists of the following components:

1. Sendspin receives the network audio stream.
2. The Sendspin media source handles FLAC and PCM audio.
3. The speaker media player processes the incoming audio.
4. The I²S interface sends audio data to the PCM5102A.
5. The DAC converts the digital audio signal into analog stereo output.

Supported codecs:
- FLAC
- PCM

## 📡 Wi-Fi

The device connects to your configured Wi-Fi network using ESPHome secrets.

Create or update your `secrets.yaml` file:

```yaml
ha_wifi: "YOUR_WIFI_SSID"
ha_wifi_pass: "YOUR_WIFI_PASSWORD"
```

If the configured Wi-Fi network is unavailable, the device provides a fallback access point:

- SSID: `SmartSpeaker Hotspot`
- Password: Configure your own password in the ESPHome YAML.

**Note:** Change the default hotspot password before deploying the device.

## 📊 Diagnostics

The configuration includes Wi-Fi signal monitoring.

Two sensors are configured:

| Sensor | Description |
|---|---|
| WiFi Signal | Raw Wi-Fi signal strength in dBm (internal) |
| WiFi Signal Percent | Approximate signal quality in percentage |

The percentage is calculated using:

```cpp
min(max(2.0f * (x + 100.0f), 0.0f), 100.0f)
```

The diagnostic sensor updates every 60 seconds.

## 🚀 Installation

### 1. Requirements

- ESP32-S3 development board
- PCM5102A DAC module
- ESPHome installed or available through Home Assistant
- Wi-Fi network
- Home Assistant instance

### 2. Configure secrets

Add your Wi-Fi credentials to `secrets.yaml` as described above.

### 3. Flash the firmware

1. Connect the ESP32-S3 to your computer via USB.
2. Open ESPHome.
3. Add a new device or import the YAML configuration.
4. Select the appropriate ESP32-S3 board.
5. Compile and install the firmware.

### 4. Connect to Home Assistant

Once booted, the device connects to Wi-Fi and becomes available through the ESPHome native API.

The media player will appear as:

`Smart Speaker`

The initial volume is automatically set to 7% after Wi-Fi connectivity is established.

## 🔄 OTA Updates

The firmware supports encrypted ESPHome OTA updates.

After the initial USB installation, subsequent firmware updates can be performed wirelessly through ESPHome.

## 📁 Project structure

```text
SmartSpeaker/
├── smartspeaker.yaml
├── secrets.yaml
└── README.md
```

## 📝 Notes

The audio output requires an external PCM5102A DAC.

The configured audio sample rate is 48 kHz.

The media source supports FLAC and PCM codecs.

PSRAM is enabled to provide additional memory for audio processing.

The default startup volume is intentionally low (7%).

The fallback Wi-Fi access point should only be used for recovery and configuration.

## 📜 License

Choose a license for this project before distributing or publishing it.

SmartSpeaker – A DIY network audio speaker built with ESP32-S3, ESPHome, PCM5102A and Sendspin.

