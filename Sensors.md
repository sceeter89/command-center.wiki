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

## Requirements

## Configuration

## Output state

```json
```

# Hygrometer

## Requirements

## Configuration

## Output state

```json
```

# Barometer

## Requirements

## Configuration

## Output state

```json
```

# Weather forecast

## Requirements

## Configuration

## Output state

```json
```