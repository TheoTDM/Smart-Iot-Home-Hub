# Smart Alarm System with Sleep Tracking

This project uses an ESP32, speaker, joystick button, and the Blynk IoT platform to create a connected alarm clock.
It plays a fun melody when the alarm triggers, tracks sleep duration, and sends a notification to Make.com with the time you slept.

## Hardware Requirements
- ESP32 development board
- Piezo buzzer or speaker
- Joystick module with button
- Power supply for ESP32
- Smartphone with Blynk app installed

## Pin Connections
- Joystick Button: GPIO 32
- Speaker: GPIO 26

## Features
- Set alarm time remotely using the Blynk app
- Play "Never Gonna Give You Up" melody as the alarm tone
- Joystick button used to stop the alarm
- Automatically records sleep start and wake-up time
- Calculates total hours slept and sends a notification via Make.com webhook
- Time synced using NTP
- Supports UTC offset for local timezone adjustments

## Video
- https://youtu.be/qRPGj36vkL0?t=51

## Credits
- Theodore_Dai_Maman #211541594
- Omer_Dan #322952466
- Amit_Kaminsky #207487661

## Setup Instructions
1. Install required libraries in Arduino IDE:
   - Blynk
   - WiFi
   - HTTPClient
   - TimeLib

2. Update the following in the code:
   - `ssid` and `password` with your WiFi credentials
   - `BLYNK_AUTH_TOKEN` with your Blynk auth token
   - `makeWebhookUrl` with your Make.com webhook URL
   - (Optional) Adjust `UTC_OFFSET` for your local timezone

3. Upload the code to your ESP32

## Notes
- Alarm only plays when the current time matches the set alarm time
- You can set or disable the alarm remotely through the Blynk app
- Sleep tracking is based on the time the alarm was activated and stopped
- Melody can be customized in the `melody[]` array
