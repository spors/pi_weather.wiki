# Weather Station

This Wiki describes the implementation of an internet weather station using

* The [Raspberry Pi 2](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
* The [WeeWx](http://www.weewx.com/) weather station software
* Custom sensors for windspeed, wind direction, temperature, pressure


## Hardware

### Windspeed
* [froggit cup anemometer](http://www.froggit.de/product_info.php/info/p138_ersatz-windgeschwindigkeitssensor-fuer-wh1080.html)

### Wind Direction

* [froggit wind vane](http://www.froggit.de/product_info.php/info/p139_ersatz-windrichtungssensor-fuer-wh1080.html)

### Water Temperature

* [DS18B20](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/DS18B20.html) temperature sensor for water temperature

### Pressure/Temperature

* [adafruit BMP180](https://www.adafruit.com/products/1603) barometric pressure/temperature sensor

### Schematic

![](https://raw.githubusercontent.com/wiki/spors/pi_weather/schematic.jpg)

[High-resolution PDF](https://raw.githubusercontent.com/wiki/spors/pi_weather/schematic.pdf)


## Software

### Basic Operation

The measurements from the sensors are collected by a Python script and written into a file as parameter/value pairs. The measurements are then read by the fileparse device driver of weewx. At the current state weewx runs under Python 2 and the sensor daemon under Python 3.


### Installation

The installation instructions base on Rasbian Jessie (May 2016)


1. Activate the following features using `raspi-config` ->  ‚Advanced Options‘: SPI, I2C, 1-Wire, GPIO Server

2. Install SPI modules for Python 3: `sudo pip3 install spidev`

3. Install the Python module for the BMP180 pressure/temperature sensor. So far the module is not Python 3 ready. However, [pull request #8](https://github.com/adafruit/Adafruit_Python_BMP/pull/8) contains the required changes and has to be applied for proper operation.
    
    1. `git clone https://github.com/adafruit/Adafruit_Python_BMP.git`
    2. `cd Adafruit_Python_BMP`
    3. `git fetch https://github.com/campenberger/Adafruit_Python_BMP 2015-08-09-type_conversions`
    4. `sudo python3 setup.py install`

4. Download and install [weewx](http://www.weewx.com/). Instructions can be found [here](http://www.weewx.com/docs/debian.htm)

5. Optional install of apache2 `sudo apt-get install apache2`

6. Clone the pi_weather repository `git clone https://github.com/spors/pi_weather`

If everything went well you should be able to start the sensor deamon

```
cd pi_weather
sudo python3 sensord.py
```


### Configuration of weewx

The measurements are read by the fileparse device driver of weewx. This driver is located under `/usr/share/weewx/extensions/fileparse` and has to be copied to the user extensions directory of weewx

```
cd /usr/share/weewx/extensions/fileparse
cp /bin/user/fileparse.py ../../user
```


The configuration file `/etc/weewx/weewx.conf` should look like

```
station_type = FileParse

[FileParse]
    poll_interval = 2.5          # number of seconds
    path = /home/pi/wxdata.txt   # location of data file
    driver = user.fileparse
```


## Live Reporting

I wanted to explore the possibility of a "live" weather display. A first proof of concept has been realized by feeding the sensor data to the [steel series gauges](https://kenai.com/projects/steelseries) via websockets/JSON using the following components

* a websocket server written in Python which regularly parses the data file and sends JSON messages to the client
* a HTML5 client using the [HTML5 Canvas port of the SteelSeries component library](https://github.com/HanSolo/SteelSeries-Canvas) displaying the data "live"


## Impressions 
### First Setup

![](https://raw.githubusercontent.com/wiki/spors/pi_weather/20160220_125355.jpg)
![](https://raw.githubusercontent.com/wiki/spors/pi_weather/20160227_135113.jpg)
