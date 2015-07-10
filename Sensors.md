# Alarm
Alarm sensor reads information exposed via programmable output pins of alarm control panel. In my case there are two output pins, one of them indicates whether alarm is armed, second whether some intrusion has been detected.

## Requirements
There are no software prerequisites required to run plugin.

## Configuration
To properly run plugin, you need to properly set pin numbers in constants in `alarm.py`:
```python
ALARM_ARMED_PIN = XX
ALARM_ALERT_PIN = XX
```

## Output state

```json
{
   "armed": true,
   "alert": false
}
```

# Thermometer
Thermometer sensor reads state from 1-wire thermometer: DS18B20. Instructions on how to wire up this sensor to Raspberry Pi you can be found [here](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/overview).

## Requirements
You should load required kernel modules as stated in instructions. If you use most recent version of Raspbian be sure to correctly configure device tree as described [here](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=98318)

## Configuration
The only thing that should be configured is yours 1-wire thermometer's device ID. In my case it's `28-000006285400`. You should paste correct device id to following variable:
```python
W1_DEVICE_ID = '28-000006285400'
```

## Output state

```json
{
   "value": 23.512,
   "unit": "Celsius",
   "unit_symbol": "C"
}
```

# Hygrometer
Hygrometer sensor uses information from DHT-11 humidity sensor. Currently it uses solution described [here](https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/overview). 

## Requirements
For sensor to run properly it's required to follow all steps in link above. After cloning [GitHub sources](https://github.com/adafruit/Adafruit_Python_DHT) there, you should copy script: `./tools/humidity_reader.py` to `examples` directory. Out of the box, I assume that you have cloned `Adafruit_Python_DHT` sources to `/usr/src/`, if that assumption isn't valid, then please update following variable in `hygrometer.py`:
```python
HUMIDITY_READ_CMD_FORMAT = 'python /usr/src/Adafruit_Python_DHT/examples/humidity_reader.py {sensor} {pin}'
```

## Configuration
There are two variables to adjust in `hygrometer.py` to run properly:

1. `SENSOR` - should contain model of hygrometer that you've wired up: 11 for DHT-11, 22 for DHT-22, 2302 for AM2302.
1. `PIN` - should point at pin number, to which sensor is connected.

## Output state

```json
{
   "value": 34,
   "unit": "Percent",
   "unit_symbol": "%"
}
```

# Barometer
Barometer sensor reads information from [BMP180](http://www.bosch-sensortec.com/en/homepage/products_3/environmental_sensors_1/bmp180_1/bmp180) device.

## Requirements
For sensor to run properly you need to clone this Adafruit [repository](https://github.com/adafruit/Adafruit-Raspberry-Pi-Python-Code) to `/usr/src/` directory. If you choose another directory, please update path in file `barometer.py`:
```python
PRESSURE_READ_CMD = '/usr/src/Adafruit-Raspberry-Pi-Python-Code/Adafruit_BMP085/pressure_reader.py'
```
Copy file from `./tools/pressure_reader.py` to `/usr/src/Adafruit-Raspberry-Pi-Python-Code/Adafruit_BMP085/`, and your ready to go.

## Configuration
No further configuration is required.

## Output state
Apart from atmospheric pressure, sensor outputs temperature read from barometer. As barometer is stored inside my box, temperature might be used to prevent box from overheating.

```json
{
   "value": 1018,
   "unit": "hectopascal",
   "unit_symbol": "hPa",
   "internal_temperature": 26.5
}
```

# Weather forecast
Weather forecast sensor reads information provided by http://www.worldweatheronline.com/ service. 

## Requirements
To run sensor correctly, internet connection is required.

## Configuration
You should copy file from `./config/weather.ini` to `/etc/command_center/weather.ini` and edit it according to following hints:

1. `api_url` - address of worldweatheronline API service. On the moment of writing it's: http://api.worldweatheronline.com/free/v2/weather.ashx
1. `location_query` - location for which weather will be checked. In form "city,country", e.g. Cracow,Poland
1. `api_key` - your API key generated via worldweatheronline portal

## Output state
Output state consists of two parts:

1. Containing information about current weather
1. Containing forecast for next 8 readings, entries interval is 3 hours, so it makes 24h ahead.

Readings units are as follows. All values are integers.

* cloud_cover - percent
* humidity - percent
* temperature - Celsius degrees
* felt_temperature - Celsius degrees
* visibility - percent
* chance_of_rain - percent

```json
{
   "current": {
      "cloud_cover": 23,
      "humidity": 33,
      "temperature": 20,
      "felt_temperature": 24,
      "visibility": 76
   },
   "forecast": [
      {
         "chance_of_rain": 2,
         "temperature": 28,
         "felt_temperature": 33,
         "humidity": 32,
         "cloud_cover": 5,
         "visibility": 80
      },
      {
         "chance_of_rain": 2,
         "temperature": 28,
         "felt_temperature": 33,
         "humidity": 32,
         "cloud_cover": 5,
         "visibility": 80
      },
      ...
   ]
}

```