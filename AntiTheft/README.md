# Anti-Theft Intruder Alert System

This project uses an ESP32, ultrasonic sensor, and IR blaster to detect motion within a defined distance.
If movement is detected, it turns on a Samsung TV (as a scare tactic) and sends an alert to a Make.com webhook.
The system can be remotely enabled or disabled using the Blynk app.

## Hardware Requirements
- ESP32 development board
- Ultrasonic distance sensor (HC-SR04 or similar)
- IR LED for sending Samsung TV remote codes
- Power supply for ESP32
- Smartphone with Blynk app installed

## Pin Connections
- Ultrasonic Trigger Pin: GPIO 16
- Ultrasonic Echo Pin: GPIO 17
- IR Send Pin: GPIO 4

## Features
- Remotely enable or disable the system via Blynk (V3)
- Monitors distance in front of the sensor
- If an object is detected closer than 80 cm:
  - Turns on Samsung TV using IR remote signal
  - Sends an alert with distance info via Make.com webhook
- Prevents repeated notifications until object is cleared
- Serial output for real-time monitoring and debugging

## Video
- https://youtu.be/qRPGj36vkL0?t=166

## Credits
- Theodore_Dai_Maman #211541594
- Omer_Dan #322952466
- Amit_Kaminsky #207487661

## Setup Instructions
1. Install required libraries in Arduino IDE:
   - Blynk
   - WiFi
   - HTTPClient
   - IRremote

2. Update the following in the code:
   - WiFi credentials (`ssid` and `password`)
   - `BLYNK_AUTH_TOKEN` with your Blynk auth token
   - `makeWebhookUrl` with your Make.com webhook URL

3. Upload the code to your ESP32

## Notes
- Distance threshold can be adjusted via `DISTANCE_THRESHOLD`
- Works best in environments without too much background movement
- Make sure the IR LED is facing the TV with a clear line of sight
- The system checks for movement every 5 seconds when enabled
