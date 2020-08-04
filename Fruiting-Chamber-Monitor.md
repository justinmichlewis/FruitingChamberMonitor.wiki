## Summary
This project monitors the health (Temp, Humidity, CO2) of a fruiting chamber and allows for
1. Automated exhaust of carbon build up 
2. Scheduling fan run times
3. Video streaming inside the chamber

[Youtube Demo Video](https://www.youtube.com/watch?v=qMxfokyfv3U)

## Tech Stack
### Client
* React

### Server
* Node.js / Express (REST API)
* Python (FAN CONTROLLER, VIDEO STREAM, CO2 SENSOR)
* Raspbian OS
### Hardware
* Raspberry Pi 3
* Raspberry Pi Camera Module V2
* DHTT22 Temperature and Humidity Sensor
* Adafruit CCS811 Air Quality Sensor
* 120mm Computer Case Fans
* 1K Oham Resistor
* 2N2222 Transistor 

### Shitty Hardware Schematic
![schematic](https://i.imgur.com/k0ZcbNF.jpg)

![IMG1](https://imgur.com/xgm1Dy5.jpg)

![IMG2](https://imgur.com/pcnusAy.jpg)