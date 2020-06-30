## Summary
This project monitors the health (Temp, Humidity, CO2) of a fruiting chamber and allows for automated exhaust of carbon build up and predefined exhaust times as well as video streaming inside the chamber.

[Youtube Demo Video](https://www.youtube.com/watch?v=lIYo7EaiHag&lc=Ugzhuy4I1D_ymD09JGF4AaABAg)

Not shown in video is 1) Video Live Stream 2) CO2 Sensor

## Tech Stack
### Client
* React
* Axios
* react-guage-chart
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

[https://i.imgur.com/Fza89Np.png](fruitingchamber)