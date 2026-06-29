# Weather-Reactive LED Closet

This project uses an ESP32 with a light sensor and NeoPixel LED strip to create a weather-reactive lighting system.

## Hardware Requirements
- ESP32 development board
- NeoPixel LED strip
- Light sensor (analog)
- Power supply for LED strip

## Pin Connections
- LED Strip Data: GPIO 15
- Light Sensor: GPIO 34 (Analog input)

## Features
- Detects ambient light to activate the system
- Fetches weather data for the configured location
- Changes LED colors based on temperature:
  - Blue: ≤ 18°C (Cold)
  - Blue to Yellow: 18-25°C
  - Yellow to Red: 25-30°C
  - Red: ≥ 30°C (Hot)

## Video
- https://youtu.be/qRPGj36vkL0?t=104

## Credits
- Theodore_Dai_Maman #211541594
- Omer_Dan #322952466
- Amit_Kaminsky #207487661

## Setup Instructions
1. Install required libraries in Arduino IDE:
   - Adafruit NeoPixel
   - ArduinoJson
   - WiFi
   - HTTPClient
   - Blynk

2. Update the following in the code (`WeatherCloset.ino` and `Weather.ino`):
   - WiFi credentials (`ssid` and `password`)
   - `BLYNK_AUTH_TOKEN` with your Blynk auth token
   - `tomorrowApiKey` in `Weather.ino` with your own [Tomorrow.io](https://www.tomorrow.io/) API key
   - The location passed to `weather.setLocation(...)` (geographic coordinates, e.g. `"32.1624,34.8447"`)
   - Number of LEDs in your strip (`NUM_LEDS`)
   - Adjust `LIGHT_THRESHOLD` based on your sensor readings

3. Upload the code to your ESP32

## Notes
- Weather is checked every 1 minute when light is detected
- System turns off the LEDs when it's dark
- Temperature thresholds can be adjusted in the code
