# FlightControllerRX

FlightControllerRX is a telemetry receiver for a flight controller. It listens to RF24 data packets, decodes multiple sensor values, displays them on a 20x4 I2C LCD, and logs telemetry to an SD card in JSON format.

![Photo](images/1.png "Photo")

Video: https://youtu.be/_tuZxJ3qKRI

## What It Does
- Receives telemetry packets over nRF24L01+ radio.
- Displays live data pages on a 20x4 LCD (attitude, GPS, environment, and power).
- Detects link loss and shows offline state after a timeout.
- Logs telemetry to SD card at a fixed interval.
- Stores data in JSON for easy post‑processing.

## Telemetry Fields (from code)
- Orientation: `x`, `y`, `z`, `roll`, `pitch`, `yaw`
- GPS: `latitude`, `longitude`, `time`, `date`
- Environment: `temp`, `pressure`, `humidity`, `height`
- Power/propulsion: `rpm`, `thrust`, `power`, `air`

## Hardware & Libraries
- nRF24L01+ radio module (RF24 library)
- 20x4 LCD with I2C backpack (LiquidCrystal_I2C)
- SD card module (SD library)
- ArduinoJson for log formatting

## Build Notes
- PlatformIO project (`platformio.ini` included).
- Default pin mapping in `FlightControllerRX.ino`:
  - RF24: `CE_PIN=49`, `CS_RF_PIN=53`
  - SD: `CS_SD_PIN=48`
  - Button: `BTN_PIN=36`

## How It Works (Summary)
1. RX listens on the RF24 pipe and reads `DataPackage` payloads.
2. Incoming sensor values update the LCD and internal state.
3. Every `LOG_INTERVAL` seconds, data is saved to the SD card.
4. If no packets arrive for `TIMEOUT` seconds, the link is marked offline.