# RpiPWMOutput

`pibot.rpipwm.RpiPWMOutput`

A PWM output connected to a Raspberry Pi.
Inherits from `PWMOutput`

## Methods

- `set(width : float)`\
Set the pulse width of the output

## \_\_init\_\_

Create a Raspberry Pi PWM output

 Parameters

- `pin : int`\
The output pin of the Raspberry Pi using the BCM number
- `freq : int, optional`\
The PWM frequency, in hertz

 Returns

None

## set

Set the pulse width of the output

 Parameters

- `width : float`\
The pulse width in the range [0.0,1.0]

 Returns

None
