# BaseRobot

`pibot.base.baserobot.BaseRobot`

The central robot that handles all functionality and data.

## Attributes

- `data : DataTable`\
Robot data which can be accessed by other devices connected to the robot
- `running : bool`\
The state of if the robot is running

## Methods

- `run()`\
Gets called periodically when the robot is running
- `stop()`\
Gets called when the robot stops. Used to stop all actuators
- `triggered(trigger : str)`\
Checks if a trigger is currently active
- `trigger_start(trigger : str)`\
Activate a trigger
- `trigger_end(trigger : str)`\
Deactivate a trigger

## \_\_init\_\_

Create a robot

 Returns

None

## run

Gets called periodically when the robot is running

 Returns

None

## stop

Gets called when the robot stops. Used to stop all actuators

 Returns

None

## trigger\_end

Deactivate a trigger

 Parameters

- `trigger : str`\
The name of the trigger

 Returns

None

## trigger\_start

Activate a trigger

 Parameters

- `trigger : str`\
The name of the trigger

 Returns

None

## triggered

Checks if a trigger is currently active

 Parameters

- `trigger : str`\
The name of the trigger

 Returns

- `active : bool`\
If the trigger is active
