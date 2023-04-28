# Command

An object representing an action. A command runs when scheduled and is interrupted when its condidiont is met.
A command consists of four functions - initialize, execute, until, and end.
initialize runs when the command first starts
execute runs repeatedly until the command stops running
until returns a condition that will interrupt the command when true
end runs when the command ends or is interrupted
...

## Attributes

- `name : str`\
the name of the command
- `running : bool`\
whether or not the command is currently running
- `started : bool`\
whether or not the command has been started

## Methods

- `run()`\
Runs the command and calls one of the four handlers
- `reset()`\
Resets the command
- `stop()`\
Stops execution of the command
- `initialize(handler: callable)`\
Sets the initialize handler and returns the command for function chaining
- `execute(handler : callable)`\
Sets the execute handler and returns the command for function chaining
- `until(handler : callable)`\
Sets the until handler and returns the command for function chaining
- `end(handler : callable)`\
Sets the end handler and returns the command for function chaining
- `with_name(name : str)`\
Sets the name and returns the command for function chaining
- `__repr__()`\
Returns a string representation of the command
