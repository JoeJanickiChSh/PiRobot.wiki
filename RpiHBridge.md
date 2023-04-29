# RpiHBridge

`pibot.rpihbridge.RpiHBridge`

An motor controller for an h-bridge motor driver connected to a Raspberry Pi.
Inherits from `Motor`

## Methods

- `set(speed : float)`\
Set the speed of the motor
- `stop()`\
Stop the motor
- `get()`\
Get the speed of the motor

## \_\_init\_\_

Create a Raspberry Pi H-Bridge controller

 Parameters

- `pin0 : int`\
The first output pin using the BCM number
- `pin1 : int`\
The seconds output pin using the BCM number
- `inverted : bool, optional`\
Invert the motor
- `pwm_freq : int, optional`\
The PWM frequency, in hertz

 Returns

None

## get

Get the speed of the motor

 Returns

- `speed : float`\
The speed of the motor

## set

Set the speed of the motor

 Parameters

- `speed : float`\
The speed of the motor in the range [-1.0,1.0] 1.0 being full speed and -1.0 being full speed reversed

 Returns

None

## stop

Stop the motor

 Returns

None
