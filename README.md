# Smart Home Hub — IoT Final Project

An ESP32-based smart home hub made up of five independent IoT "gadgets." Each gadget is its own ESP32 sketch that reads a physical sensor or drives a physical actuator, is monitored/controlled remotely through the [Blynk](https://blynk.io/) app, and pushes real-time alerts through [Make.com](https://www.make.com/) webhooks.

Full write-up on Instructables: [Smart Home Hub - IoT Project](https://www.instructables.com/Smart-Home-Hub-IoT-Project/)

## System Architecture

```
 Physical inputs                ESP32 (per gadget)               Digital layer
 ───────────────                ───────────────────               ─────────────
 Light sensor      ─┐                                         ┌─▶ Weather API
 Joystick button   ─┤                                         │
 Sonar sensor       ┼──▶  Wi-Fi + sensor/actuator logic  ──────┼─▶ Blynk (dashboard)
 Water sensor       │                                         │
 Sound sensor       │                                         ├─▶ Make.com (automation / webhooks)
                     │                                         │
 Physical outputs    │                                         └─▶ Messenger bot / data spreadsheet
 ────────────────   ─┘
 LED strip
 IR LED lamp
 Speaker
```

- **Physical inputs (5):** light sensor, joystick button, sonar (ultrasonic) sensor, water level sensor, sound sensor
- **Physical outputs (3):** NeoPixel LED strip, IR LED lamp, speaker
- **Digital layer:** ESP32 microcontroller, a weather API, the Blynk dashboard app, the Make.com automation platform, a messenger bot, and a data spreadsheet for logging

## The 5 Gadgets

| Module | Description | Physical I/O |
|---|---|---|
| [AlarmSystem](AlarmSystem/) | Blynk-controlled alarm clock with sleep tracking; plays a melody on the speaker and reports hours slept via webhook | Joystick button → Speaker |
| [AntiTheft](AntiTheft/) | Ultrasonic intruder detection that fires an IR "scare" signal at a TV and sends a webhook alert | Sonar sensor → IR lamp |
| [DogWater](DogWater/) | Monitors a dog's water bowl level and alerts when it's empty | Water sensor |
| [SoundLevel](SoundLevel/) | Tracks ambient noise with a 15-second weighted average and alerts on loud spikes | Sound sensor |
| [WeatherCloset](WeatherCloset/) | Light-triggered NeoPixel strip that changes color based on live outdoor temperature | Light sensor → LED strip |

Each module folder has its own `README.md` with hardware requirements, pin connections, features, and setup instructions.

## Wiring Diagram

![Wiring diagram](docs/assets/wiring-diagram.png)

The original [Fritzing](https://fritzing.org/) source is in [`docs/assets/System Wiring Setup.fzz`](<docs/assets/System Wiring Setup.fzz>).

## Blynk Datastreams

| Pin | Name | Type | Used in | Purpose |
|---|---|---|---|---|
| V0 | Time | String | AlarmSystem | Sets the alarm time via Blynk's Time Input widget (`BLYNK_WRITE(V0)`) |
| V1 | Alarm | Integer (0–1) | AlarmSystem | Enables/disables the alarm (`BLYNK_WRITE(V1)`) |
| V2 | — | — | — | Unused |
| V3 | Theft | Integer (0–1) | AntiTheft, DogWater | Enables/disables anti-theft detection and water-level alerts (`BLYNK_WRITE(V3)`) |
| V4 | Noise level | Integer (0–50) | SoundLevel | Normalized 15-second weighted average sound level |
| V5 | Alarm LED | Integer (0–1) | AntiTheft | Set to 1 when an intruder is detected |
| V6 | Temperature | Integer (-20–40 °C) | WeatherCloset | Current temperature from the weather API |
| V7 | Noise | String | SoundLevel | Noise level status: `LOW` / `MED` / `HIGH` |
| V8 | Dog | String | DogWater | Water bowl status: `"Bowl is FULL"` / `"NOTICE! Bowl is EMPTY"` |

The project implements 6 scenarios (per the course guidelines) across these 5 gadgets — the alarm clock alone covers 2 scenarios (setting/triggering the alarm, and sleep tracking).

## Demo Video

Full walkthrough: https://youtu.be/qRPGj36vkL0

| Gadget | Timestamp |
|---|---|
| DogWater | [0:12](https://youtu.be/qRPGj36vkL0?t=12) |
| AlarmSystem | [0:51](https://youtu.be/qRPGj36vkL0?t=51) |
| SoundLevel | [2:05](https://youtu.be/qRPGj36vkL0?t=125) |
| WeatherCloset | [1:44](https://youtu.be/qRPGj36vkL0?t=104) |
| AntiTheft | [2:46](https://youtu.be/qRPGj36vkL0?t=166) |

## Setup

Each sketch needs its own credentials filled in before it will run — none are included in this repo:

- Wi-Fi `ssid` / `password`
- Blynk `BLYNK_TEMPLATE_ID`, `BLYNK_TEMPLATE_NAME`, `BLYNK_AUTH_TOKEN`
- `makeWebhookUrl` — a Make.com webhook URL (used by AlarmSystem, AntiTheft, DogWater, SoundLevel)
- `tomorrowApiKey` and a location — a [Tomorrow.io](https://www.tomorrow.io/) API key (used by WeatherCloset, in `Weather.ino`)

See each module's README for its exact pin connections and required libraries.

## Credits

- Theodore Dai Maman
- Omer Dan
- Amit Kaminsky
