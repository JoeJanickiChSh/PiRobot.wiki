# DataTable

`pibot.base.datatable.DataTable`

A table that handles robot data

## Attributes

- `entries : dict`\
A dict of key, value pairs for each entry

## Methods

- `put_number(key : str, value : float)`\
Put a number in the table
- `put_boolean(key : str, value : bool)`\
Put a boolean in the table
- `put_text(key : str, value : str)`\
Put a string in the table
- `get_number(key : str, default : float)`\
Get a number from the table
- `get_boolean(key : str, default : bool)`\
Get a boolean from the table
- `get_text(key : str, default : str)`\
Get a string from the table
- `put_pose2d(key : str, pose : Pose2d)`\
Put a 2D pose in the table
- `get_pose2d(key : str)`\
get a 2D pose from the table
- `put_pose3d(key : str, pose : Pose3d)`\
Put a 3D pose in the table
- `get_pose3d(key : str)`\
get a 3D pose from the table

## \_\_init\_\_

Create a data table

 Returns

None

## get\_boolean

Get a boolean from the table

 Parameters

- `key : str`\
The key of the entry
- `default : bool, optional`\
The default value to return when failing

 Returns

- `value : bool`\
The value of entry

## get\_number

Get a number from the table

 Parameters

- `key : str`\
The key of the entry
- `default : float, optional`\
The default value to return when failing

 Returns

- `value : float`\
The value of entry

## get\_pose2d

Get a 2D pose from the table
- `key : str`\
The key of the entry

 Returns

- `pose : Pose2d`\
The value of entry

## get\_pose3d

Get a 3D pose from the table
- `key : str`\
The key of the entry

 Returns

- `pose : Pose3d`\
The value of entry

## get\_text

Get a string from the table

 Parameters

- `key : str`\
The key of the entry
- `default : str, optional`\
The default value to return when failing

 Returns

- `value : str`\
The value of entry

## put\_boolean

Put a boolean in the table

 Parameters

- `key : str`\
The key of the entry
- `value : bool`\
The value of the entry

 Returns

None

## put\_number

Put a number in the table

 Parameters

- `key : str`\
The key of the entry
- `value : float`\
The value of the entry

 Returns

None

## put\_pose2d

Put a 2D pose in the table

 Parameters

- `key : str`\
The key of the entry
- `pose : Pose2d`\
The value of the entry

 Returns

None

## put\_pose3d

Put a 3D pose in the table

 Parameters

- `key : str`\
The key of the entry
- `pose : Pose3d`\
The value of the entry

 Returns

None

## put\_text

Put a string in the table

 Parameters

- `key : str`\
The key of the entry
- `value : str`\
The value of the entry

 Returns

None
