# PID

`pibot.base.pid.PID`

A basic PID controller
...

## Attributes

- `kP : float`\
the proportional coefficient
- `kI : float`\
the integral coefficient
- `kD : float`\
the derivative coefficient

## Methods

- `calculate(error : float)`\
Calculate the output based on an input error

## \_\_init\_\_

Construct a PID controller

 Parameters

- `kP : float, optional`\
the proportional coefficient
- `kI : float, optional`\
the integral coefficient
- `kD : float, optional`\
the derivative coefficient

 Returns

None

## calculate

Construct a PID controller

 Parameters

- `kP : float`\
the proportional coefficient
- `kI : float`\
the integral coefficient
- `kD : float`\
the derivative coefficient

 Returns

- `output : float`\
The output of the PID Controller
