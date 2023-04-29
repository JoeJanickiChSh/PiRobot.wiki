# Sequence

`pibot.base.commands.sequence.Sequence`

A command that contains a list of commands that run sequentially one after the other.
Inherits from `Command`

## Methods

- `__repr__()`\
Returns a string representation of the command

## \_\_init\_\_

Creates a sequence command

 Parameters

- `name : str`\
The name of the command
- `*cmds : Command`\
A sequence of commands to be run sequentially

 Returns

None

## end

Sets the end handler and returns the command for function chaining

 Parameters

- `handler : callable`\
The function to be called when the command ends

 Returns

- `self : Command`\
The command for function chaining

## execute

Sets the execute handler and returns the command for function chaining

 Parameters

- `handler : callable`\
The function to be called when the command is executing

 Returns

- `self : Command`\
The command for function chaining

## initialize

Sets the initialize handler and returns the command for function chaining

 Parameters

- `handler : callable`\
The function to be called when the command is first run

 Returns

- `self : Command`\
The command for function chaining

## reset

Resets the command

 Returns

None

## run

Runs the command and calls one of the four handlers

 Returns

None

## stop

Stops execution of the command

 Returns

None

## until

Sets the until handler and returns the command for function chaining

 Parameters

- `handler : callable`\
The function that returns True if the interrupting condition is met

 Returns

- `self : Command`\
The command for function chaining

## with\_name

Sets the name and returns the command for function chaining

 Parameters

- `name : str`\
The name of the command

 Returns

- `self : Command`\
The command for function chaining
