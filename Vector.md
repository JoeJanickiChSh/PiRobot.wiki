# Vector

A 1-4 component vector
...

## Attributes

- `x : float`\
the x component
- `y : float`\
the y component
- `z : float`\
the z component
- `w : float`\
the w component

## Methods

- `from_color(color : tuple[int])`\
Construct a 3 component vector from a color
- `length()`\
Get the magnitude of the vector
- `normalize()`\
Return the vector normalized as a unit vector
- `dot(other : Vector)`\
Return the dot product of the vector and another vector
- `to_color()`\
Return a color from the vector
- `__add__(other : Vector)`\
Return the sum of the vector and another vector
- `__sub__(other : Vector)`\
Return the difference of the vector and another vector
- `__mul__(other : float)`\
Return the product of the vector multiplied by a scalar
