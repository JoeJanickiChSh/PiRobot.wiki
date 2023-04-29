# Pose3d

A representation of where an object is in 3D space

## Methods

- `get_x()`\
Get the x position of the object
- `get_y()`\
Get the y position of the object
- `get_z()`\
Get the z position of the object
- `get_rotation()`\
Get the rotation of the object

## \_\_init\_\_

Create a 3D pose

 Parameters

- `x : Distance`\
The x position of the object
- `y : Distance`\
The y position of the object
- `z : Distance`\
The z position of the object
- `rotation : Rotation3d`\
The rotation of the object
- `to_pose2d : Pose2d`\
Project the pose down to 2D space

 Returns

None

## get\_rotation

Get the rotation of the object

 Returns

- `rotation : Rotation3d`\
The rotation of the object

## get\_x

Get the x position of the object

 Returns

- `x : Distance`\
The x position of the object

## get\_y

Get the y position of the object

 Returns

- `y : Distance`\
The y position of the object

## get\_z

Get the z position of the object

 Returns

- `z : Distance`\
The z position of the object

## to\_pose2d

Project the pose down to 2D space

 Returns

- `pose : Pose2d`\
The 2D projected pose
