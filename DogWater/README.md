# Dog Water Bowl Monitor

This project uses an ESP32 and a water level sensor to monitor your dog's water bowl.
It updates the water status in real time through Blynk and sends a notification via Make.com if the bowl is empty while the alarm is enabled.

## Hardware Requirements
- ESP32 development board
- Analog water level sensor
- Power supply for ESP32
- Smartphone with Blynk app installed

## Pin Connections
- Water Sensor: GPIO 32 (Analog input)

## Features
- Detects whether the water bowl is full or empty
- Sends real-time status updates to Blynk (V8)
- Remotely enable/disable the alert system via Blynk (V3)
- Sends a Make.com webhook notification if the bowl is empty while alarm is active
- Prevents repeated notifications until water is refilled or alarm is disabled
- Console output for debugging and live status

## Video
- https://youtu.be/qRPGj36vkL0?t=12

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
   - `WATER_THRESHOLD` based on your sensor's analog readings

3. Upload the code to your ESP32

## Notes
- System checks water level every 5 seconds
- You can view the current bowl status via the Blynk app
- Notification is only sent once per empty state to avoid spamming
- Adjust `WATER_THRESHOLD` if your sensor gives different analog readings
