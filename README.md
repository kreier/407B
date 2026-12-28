# 407B

![GitHub License](https://img.shields.io/github/license/kreier/407B)
![GitHub Release](https://img.shields.io/github/v/release/kreier/407B)

Exhibition of electronic experiments in front of Science Room 407B @ AISVN. You find the following projects displayed on acrylic glass to visualize applications for small computer and IoT.

## RFID

<img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/IMG_7965.jpg" width="20%" align="right">

This RFID reader for 125 kHz reads the 12-character ID on any matching card and displays it on a 1602 LCD. It works with the ID cards of our students and staff. See [RFID/](RFID/readme.md) for the sketches and wiring details.

## NFC

Reader for NFC tags, optionally with NDEF extension. It is RFID at 13.56 MHz, which due to the higher frequency can transmit more data — usually 1 kByte. We show the first 80 bytes on our 2004 display.

## Ultrasonic

<img src="https://raw.githubusercontent.com/kreier/407B/refs/heads/master/ultrasonic/2026-10-05a.jpg" width="20%" align="right">

We use a 40 kHz transducer and receiver to create an inaudible sound that reflects off an object in the path, and deduce the distance from the travel time. See [ultrasonic/](ultrasonic/readme.md) for the code and setup photos.

## AQI

PM 2.5 and PM 10 air quality sensor built with an ESP8266 and 1602 display, uploading readings to Sensor.Community. See [AQI global/](AQI%20global/readme.md) for indoor and outdoor sensor links.

## Pressure and temperature

BMP180.

## 3D printing

STL files for enclosures and classroom prints are available in [3Dprint/](3Dprint/readme.md).
