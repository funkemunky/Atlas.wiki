# Using Annotation Commands
Using annotations can be a much cleaner and efficient experience for developers working on large scale projects. This is a documentation on how to use Atlas's implementation.

## Usage of Parameters
Parameters | Example Arguments  | Usage
-----------|--------------------|---------------------
name() | label.argument | What the scanner will translate into the form it needs to be for players to run your commands. You can use periods (".") to indicate another argument or SPACE (" ") is required to run the command.
display() | /label argument | What will be displayed when CommandManager#runHelpMessage() method is called as a representation of how to use the command.
description | This is an example. | What will be displayed when CommandManager#runHelpMessage() method is called to describe the use of the command.
usage() | /<command> argument | The same thing as using the usage parameter in a plugin.yml. It is for Bukkit to parse the command for itself.
noPermissionMessage() | &cNo permission. | The message that is sent to the player when he/she does not have permission to the command. The example is the default message. You can also use '&' to represent the UTF color code character Minecraft uses.
playerOnly | true | Set whether or not a command must be used by a player or not.

