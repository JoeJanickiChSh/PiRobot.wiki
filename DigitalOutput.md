# DigitalOutput

`pibot.base.digitalout.DigitalOutput`

An output that writes a boolean value
...

## Attributes

- `state : bool`\
the current state of the output

## Methods

- `write(state : bool)`\
Write a value to the output
- `set()`\
Turn the output on
- `reset()`\
Turn the output off
- `pulse(time : Time, low : bool)`\
Pulse the output for a specified amount of time

## \_\_init\_\_

Creates a digital output

 Returns

None

## pulse

Pulse the output for a specified amount of time

 Parameters

- `time : Time, optional`\
How long the pulse should last
- `low : bool, optional`\
Whether it should pulse low instead of high

 Returns

None

## reset

Turn the output off

 Returns

None

## set

Turn the output on

 Returns

None

## write

Write a value to the output

 Parameters

- `state : bool`\
The value to write to the output

 Returns

None
