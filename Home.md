# Weather Station

This Wiki describes the implementation of an internet weather station using

* The [Raspberry Pi 2](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
* The [WeeWx](http://www.weewx.com/) weather station software
* Custom sensors for windspeed, wind direction, temperature, pressure

The measurements from the seonsors are collected by a python script and written in a file. The measurements are the read by the fileparse device driver of weewx. This driver is located under `extensions/fileparse` and has to be copied to the user extensions directory of weewx. The device section in `weewx.conf` has to be configured as

'''
[FileParse]
    poll_interval = 2.5          # number of seconds
    path = /home/pi/wxdata.txt   # location of data file
    driver = user.fileparse
'''

## Sensors

* [froggit cup anemometer](http://www.froggit.de/product_info.php/info/p138_ersatz-windgeschwindigkeitssensor-fuer-wh1080.html)
* [froggit wind vane](http://www.froggit.de/product_info.php/info/p139_ersatz-windrichtungssensor-fuer-wh1080.html)
* [DS18B20](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/DS18B20.html) temperature sensor for water temperature
* [adafruit BMP180](https://www.adafruit.com/products/1603) barometric pressure/temperature sensor

## First Setup

![](https://raw.githubusercontent.com/wiki/spors/pi_weather/20160220_125355.jpg)
