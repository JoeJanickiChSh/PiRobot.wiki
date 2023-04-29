# RpiOutput

`pibot.rpioutput.RpiOutput`

A digital output connected to a Raspberry Pi.
Inherits from `DigitalOutput`

## Methods

- `write(state : bool)`\
Write a state to the output

## \_\_init\_\_

Create a Raspberry Pi digital output

 Parameters

- `pin : int`\
The output pin of the Raspberry Pi using the BCM number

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

Write a state to the output

 Parameters

- `state : bool`\
The state of the output

 Returns

None
