# Weather-station
A little weather station based on a C3-mini.

This project runs on a Carenuity C3 Mini (ESP32-C3) board paired with a 0.66" 64×48 I2C OLED shield (on the right A header), a DHT11 temperature and humidity sensor, and a pushbutton on a breadboard. A single button press cycles cleanly between three views on the compact OLED display:

    Local Sensor (DHT11): Shows live room temperature and relative humidity.

    Schweinfurt Weather: Fetches current temperature and wind speed via the Open-Meteo API over Wi-Fi and parses the JSON             response with ArduinoJson.

    Clock: Synchronizes time via NTP and displays the current time and date.
