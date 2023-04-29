# Rotation2d

`pibot.base.rotation.Rotation2d`

A rotation in 2D space that can be used to rotate a vector around the z axis

## Methods

- `get_angle()`\
Get the angle of rotation
- `get_sin()`\
Get the sine of the angle
- `get_cos()`\
Get the cosine of the angle
- `get_tan()`\
Get the tangent of the angle
- `get_cot()`\
Get the cotangent of the angle
- `rotate(vector : Vector)`\
Rotate a vector around the z axis

## \_\_init\_\_

Create a 2D rotation

 Parameters

- `angle : Angle, optional`\
The angle of the rotation

 Returns

None

## get\_angle

Get the angle of rotation

 Returns

- `angle : Angle`\
The angle of rotation

## get\_cos

Get the cosine of the angle

 Returns

- `cos : float`\
The cosine of the angle

## get\_cot

Get the cotangent of the angle

 Returns

- `cot : float`\
The cotangent of the angle

## get\_sin

Get the sine of the angle

 Returns

- `sin : float`\
The sine of the angle

## get\_tan

Get the tangent of the angle

 Returns

- `tan : float`\
The tangent of the angle

## rotate

Rotate a vector around the z axis

 Parameters

- `vector : Vector`\
The vector to be rotated

 Returns

- `rotated : Vector`\
The rotated vector
