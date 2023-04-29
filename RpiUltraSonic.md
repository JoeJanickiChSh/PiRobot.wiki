# RpiUltraSonic

`pibot.rpiultrasonic.RpiUltraSonic`

An ultrasonic distance sensor connected to the Raspberry Pi

## Methods

- `get_distance()`\
Get the distance to an object

## \_\_init\_\_

Create a Raspberry Pi ultrasonic distance sensor

 Parameters

- `trig_pin : int`\
The trigger output pin of the sensor using the BCM pin number
- `echo_pin : int`\
The echo input pin of the sensor using the BCM pin number

 Returns

None

## get\_distance

Get the distance to an object

 Returns

- `distance : Distance`\
The distance reading from the sensor
