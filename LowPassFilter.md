# LowPassFilter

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
