# Weather Station

This Wiki describes the implementation of an internet weather station using

* The [Raspberry Pi 2](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
* The [WeeWx](http://www.weewx.com/) weather station software
* Custom sensors for windspeed, wind direction, temperature, pressure

The measurements from the sensors are collected by a python script and written into a file as parameter/value pairs. The measurements are then read by the fileparse device driver of weewx. This driver is located under `extensions/fileparse` and has to be copied to the user extensions directory of weewx. The device section in `weewx.conf` should look like

```
[FileParse]
    poll_interval = 2.5          # number of seconds
    path = /home/pi/wxdata.txt   # location of data file
    driver = user.fileparse
```

## Sensors

### Windspeed
* [froggit cup anemometer](http://www.froggit.de/product_info.php/info/p138_ersatz-windgeschwindigkeitssensor-fuer-wh1080.html)

### Wind Direction

* [froggit wind vane](http://www.froggit.de/product_info.php/info/p139_ersatz-windrichtungssensor-fuer-wh1080.html)

### Water Temperature

* [DS18B20](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/DS18B20.html) temperature sensor for water temperature

### Pressure/Temperature

* [adafruit BMP180](https://www.adafruit.com/products/1603) barometric pressure/temperature sensor

## Live Reporting

I wanted to explore the possibility of a "live" weather display. A first proof of concept has been realized by feeding the sensor data to the [steel series gauges](https://kenai.com/projects/steelseries) via websockets/JSON using the following components

* a websocket server written in Python which regularly parses the data file and sends JSON messages to the client
* a HTML5 client using the [HTML5 Canvas port of the SteelSeries component library](https://github.com/HanSolo/SteelSeries-Canvas) displaying the data "live"


## Impressions 
### First Setup

![](https://raw.githubusercontent.com/wiki/spors/pi_weather/20160220_125355.jpg)
![](https://raw.githubusercontent.com/wiki/spors/pi_weather/20160227_135113.jpg)
