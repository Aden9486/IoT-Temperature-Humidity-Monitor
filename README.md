# IoT Temperature and Humidity Monitoring System

## 1. Introduction

The IoT Temperature and Humidity Monitoring System is designed to measure environmental temperature and humidity using a DHT11 sensor and ESP8266 NodeMCU.

The collected sensor data is transmitted through Wi-Fi to the ThingSpeak cloud platform for online monitoring.

## 2. Objectives

- Measure temperature.
- Measure humidity.
- Send sensor readings through Wi-Fi.
- Monitor collected data using ThingSpeak.

## 3. Components Required

- ESP8266 NodeMCU
- DHT11 Sensor
- Breadboard
- Jumper Wires
- 10K Ohm Resistor
- USB Cable

## 4. Working Principle

1. The DHT11 sensor measures temperature and humidity.
2. ESP8266 NodeMCU reads the sensor values.
3. The ESP8266 connects to a Wi-Fi network.
4. The readings are sent to ThingSpeak.
5. The data can be viewed online.

## 5. Software Requirements

- Arduino IDE
- ESP8266 Board Package
- DHT Sensor Library
- ThingSpeak Library

## 6. Applications

- Weather monitoring
- Indoor environment monitoring
- Greenhouse monitoring
- Smart agriculture

## 7. Project Status

Hardware assembly and testing are pending.

## 8. Author

Aden E T

## 9. Repository Contents

- README.md
- Components.txt
- Temperature_Humidity.ino
- Circuit_Diagram.txt
