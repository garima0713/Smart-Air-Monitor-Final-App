SMART AIR MONITOR — ESP32 + APP SETUP

1) Open Smart_Air_Monitor_ESP32_Final.ino in Arduino IDE.
2) Install libraries already used by your sketch: U8g2, Adafruit Sensor, Adafruit BME280.
3) Check Wi-Fi SSID/password near the top of the sketch. Use the same Wi-Fi network for the phone and ESP32.
4) Upload to the ESP32. Open Serial Monitor at 115200 baud and note the printed IP ADDRESS.
5) In the app, enter that IP address once in ESP32 connection and tap Connect. The app polls live readings every 5 seconds.
6) AUTO mode: buzzer gives the existing automatic two-beep alert when a sensor first crosses HIGH.
7) MANUAL mode: use the Buzzer ON/OFF switch. Manual mode suppresses automatic buzzer alerts until AUTO is selected again.
8) Dust card shows the DUST_PIN raw ADC reading, not PM1.0/PM2.5/PM10. This sketch has an analog dust sensor input only and no PM concentration conversion.
9) History uses the fixed Apps Script URL in app.js. The Apps Script must implement GET ?action=history and return JSON rows. Sheet link opens the configured spreadsheet.

Note: ESP32 IP may change after router/hotspot reconnect. If it changes, update the IP in the app. Both phone and ESP32 must be on the same Wi-Fi/hotspot for local live readings.
