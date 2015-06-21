# LCD Display
This motor controls LCD Display 2 lines, 20 characters each: `LCD-AC-2002A-BIW negative blue`. It collects information from various sensors, but all of them are optional. Used sensors are:
* `now` - first line is current date and time.
* `termination` - if application is about to terminate, display presents reason, why it application has terminated: either "Closed by user." if termination is due to user interruption, or key of plugin that requested shut down procedure.
* [optional] `alarm` - if alarm is armed, then display's backlight is turned off. Once alarm is disarmed it goes on.
* [optional] `thermometer` - if this sensor is present then second line contains current temperature
* [optional] `hygrometer` - if this sensor is present then second line contains current humidity
* [optional] `barometer` - if this sensor is present then second line contains current atmospheric pressure

Code used to communicate with display, and helpful hints on how to wire it up might be found [here](https://learn.adafruit.com/drive-a-16x2-lcd-directly-with-a-raspberry-pi/overview)

## Requirements
To run this motor you need to have Python3 RPi.GPIO package installed.

## Configuration
All you need to do is to properly set Raspberry Pi GPIO pins, starting from `PIN_RS` to `PIN_BACKLIGHT`.

# E-Mail sender
This motor sends e-mails to all configured recipients every time any of these situations occurs:
* [optional] `alarm` sensor is in *alert* state, or it quits this state
* [optional] `alarm` sensor is disarmed while system is in *holiday mode* or gets back armed
* Application is in `termination` state
Furthermore, if system is in *holiday mode* then additional recipients will be notified as well.

## Requirements
Plugin will attempt to launch `/usr/bin/fswebcam` to capture still image from attached webcam. Any errors will be ignored, so it not necessary to plug webcam nor to have this application installed. Presence of any of mentioned plugins is optional.

## Configuration
You should copy file from `./config/email.ini` to `/etc/command_center/email.ini` and edit it according to following hints:
1. `smtp` - address of SMTP server to use
1. `username` - user name used to log in SMTP server
1. `password` - password used to log in SMTP server
1. `sender_email` - e-mail address that will be used as *sender* address
1. `display_name` - display name that will be used as *sender* name
1. `port` - SMTP server listen port
1. `recipients` - semicolon (;) separated list of e-mail addresses that will always be notified
1. `holiday_recipients` - semicolon (;) separated list of e-mail addresses that will be additionally notified once system is in *holiday mode*

If you decide to keep configuration not in `/etc/command_center` please update path in `EmailSender` class `__init__` method.

# Console debug output
This is simple plugin that dumps entire system state to `logging.debug` every 20 loops.

# LED

## Red

## Yellow

## Green

# SMS notifier