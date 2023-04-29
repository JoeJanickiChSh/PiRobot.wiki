# LowPassFilter

`pibot.base.lpf.LowPassFilter`

A simple multi-pole IIR low-pass filter
...

## Attributes

- `cutoff : float`\
the cutoff of the filter in the range [0.0,1.0] from fully closed to fully open

## Methods

- `set_cutoff(cutoff : float)`\
Set the cutoff of the filter
- `get_cutoff()`\
Get the filter's current cutoff
- `calculate(sample : float)`\
Calculate the filter's output based on an input sample

## \_\_init\_\_

Construct a low-pass filter

 Parameters

- `cutoff : float`\
the cutoff of the filter in the range [0.0,1.0] from fully closed to fully open
- `poles : int, optional`\
the number of poles of the filter

 Returns

None

## calculate

Calculate the filter's output based on an input sample

 Parameters

- `sample : float`\
The input sample of the first filter pole

 Returns

- `output : float`\
The output of the last filter pole

## get\_cutoff

Get the filter's current cutoff

 Returns

- `cutoff : float`\
The cutoff of the filter

## set\_cutoff

Set the cutoff of the filter

 Parameters

- `cutoff : float`\
the cutoff of the filter in the range [0.0,1.0] from fully closed to fully open

 Returns

None
