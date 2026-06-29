# Sound Level Monitor with Notification Alerts

This project uses an ESP32 and a sound sensor to monitor ambient noise levels.
It calculates a 15-second weighted average, displays real-time status in the Blynk app,
and sends a Make.com webhook notification if the noise exceeds a predefined threshold.

## Hardware Requirements
- ESP32 development board
- Analog sound sensor
- Power supply for ESP32
- Smartphone with Blynk app installed

## Pin Connections
- Sound Sensor: GPIO 33 (Analog input)

## Features
- Reads ambient sound levels every second
- Normalizes sound data to a range of 15–50
- Calculates a weighted average over 15 seconds
- Displays sound level average (V4) and status (LOW, MED, HIGH) on Blynk (V7)
- Sends a webhook alert via Make.com if average sound exceeds the threshold
- Detects and handles `millis()` overflow to ensure stability
- Serial output for debugging and real-time feedback

## Video
- https://youtu.be/qRPGj36vkL0?t=125

## Credits
- Theodore_Dai_Maman #211541594
- Omer_Dan #322952466
- Amit_Kaminsky #207487661

## Setup Instructions
1. Install required libraries in Arduino IDE:
   - Blynk
   - WiFi
   - HTTPClient

2. Update the following in the code:
   - `ssid` and `password` with your WiFi credentials
   - `BLYNK_AUTH_TOKEN` with your Blynk auth token
   - `makeWebhookUrl` with your Make.com webhook URL

3. Upload the code to your ESP32

## Notes
- The average sound level is updated every 15 seconds
- The `SOUND_THRESHOLD` (default: 25) determines when to send an alert
- The normalized range can be fine-tuned by adjusting `SOUND_MIN` and `SOUND_MAX`
- Useful for detecting disturbances, monitoring quiet zones, or classroom noise
