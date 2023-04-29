# Vector

`pibot.base.vector.Vector`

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

## \_\_init\_\_

Construct a vector

 Parameters

- `x : float, optional`\
The x component
- `y : float, optional`\
The y component
- `z : float, optional`\
The z component
- `w : float, optional`\
The w component

 Returns

None

## dot

Return the dot product of the vector and another vector

 Parameters

- `other : Vector`\
The other vector

 Returns

- `product : float`\
The dot product of the two vectors

## from\_color

Construct a 3 component vector from a color

 Parameters

- `color : tuple[int]`\
A 3-element tuple with integers from [0,255] representing R,G,B

 Returns

- `vector : Vector`\
A vector from the color information

## length

Get the magnitude of the vector

 Returns

- `length : float`\
The magnitude of the vector

## normalize

Return the vector normalized as a unit vector

 Returns

- `vector : Vector`\
The normalized vector

## to\_color

Return a color from the vector

 Returns

- `color : tuple[int]`\
A 3-element tuple with integers from [0,255] representing R,G,B
