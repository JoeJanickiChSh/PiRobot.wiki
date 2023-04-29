# Wait

`pibot.base.commands.wait.Wait`

A command that ends after a specified amount of time.
Inherits from `Command`

## \_\_init\_\_

Creates a print command

 Parameters

- `duration : Time`\
How long the command will run for before ending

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
