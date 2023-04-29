# Rotation3d

`pibot.base.rotation.Rotation3d`

A rotation in 3D space that can be used to rotate a vector using Euler angles

## Methods

- `get_x()`\
Get the pitch/angle of rotation around the x-axis
- `get_y()`\
Get the roll/angle of rotation around the y-axis
- `get_z()`\
Get the yaw/angle of rotation around the z-axis
- `get_pitch()`\
Get the pitch/angle of rotation around the x-axis
- `get_roll()`\
Get the roll/angle of rotation around the y-axis
- `get_yaw()`\
Get the yaw/angle of rotation around the z-axis
- `rotate(vector : Vector)`\
Rotate a vector around the origin with the order of pitch, roll, yaw

## \_\_init\_\_

Create a 3D rotation

 Parameters

- `pitch : Angle, optional`\
The rotation around the x-axis
- `roll : Angle, optional`\
The rotation around the y-axis
- `yaw : Angle, optional`\
The rotation around the z-axis

 Returns

None

## get\_pitch

Get the pitch/angle of rotation around the x-axis

 Returns

- `angle : Angle`\
The pitch/angle of rotation around the x-axis

## get\_roll

Get the roll/angle of rotation around the y-axis

 Returns

- `angle : Angle`\
The roll/angle of rotation around the y-axis

## get\_x

Get the pitch/angle of rotation around the x-axis

 Returns

- `angle : Angle`\
The pitch/angle of rotation around the x-axis

## get\_y

Get the roll/angle of rotation around the y-axis

 Returns

- `angle : Angle`\
The roll/angle of rotation around the y-axis

## get\_yaw

Get the yaw/angle of rotation around the z-axis

 Returns

- `angle : Angle`\
The yaw/angle of rotation around the z-axis

## get\_z

Get the yaw/angle of rotation around the z-axis

 Returns

- `angle : Angle`\
The yaw/angle of rotation around the z-axis

## rotate

Rotate a vector around the origin with the order of pitch, roll, yaw

 Parameters

- `vector : Vector`\
The vector to be rotated

 Returns

- `rotated : Vector`\
The rotated vector
