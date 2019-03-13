* #### [add_theme](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#add_theme)
* #### [CommandRef.new](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#commandrefnew)
* #### [update_theme](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#update_theme)
* #### [Command.new](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#commandnew)
* #### [new_line](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#new_line)
* #### [append_message / write](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#append_message-or-write)
* #### [send_message / write_line](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#send_message-or-write_line)
* #### [append_message_no_event](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#append_message_no_event)
* #### [warn / success / error](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#warn--success--error-1)
* #### [Colors](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#colors)
* #### [BBCode](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#bbcode)
* #### [CallRights](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Functions#callrights)



***
* ### add_theme

```gdscript
# @param 1: themeName 
# @param 2: titleBarColor
# @param 3: backgroundColor 
# @param 4: lineEditColor
# @param 5: textColor 
# @param 6: buttonColor
# @param 7: roundedTitleBar (edged or round)

func add_theme(themeName : String, textColor, \
		dockingStation, \
		showTitleBar, roundedTitleBar, titleBarColor, \
		backgroundColor, \
		showLine, lineEditColor, \
		showButton, buttonColor, \
		showTextBackground = false, textBackgroundColor = Color(0.0, 0.0, 0.0, 0.3),\
		animation = "slide_in_console_2", hideScrollBar = false):

#testConsole.add_theme("test", Color.black, "custom", true, true, Color.azure,\
#			Color.white, false, Color.white, false, Color.white, \
#			false, Color.white, \
#			"slide_in_console_2",false)
```
***
* ### CommandRef.new
```gdscript
const ConsoleRights = preload("res://console/console_rights.gd")
# @param 1: reference to the 'function' owner
# @param 2: function name (reference) 
# @param 3: what kind of reference
# @param 4: arguments amount 
#   -> (either single decimal, Array or VARIADIC_COMMANDS ([1, 2], would mean 1 or 2 arguments have to be passed on)

var printRef = CommandRef.new(obj, ref : String, type, argsExpected)
#var printRef = CommandRef.new(self, "my_print", CommandRef.COMMAND_REF_TYPE.FUNC, 1)
```
***
* ### **update_theme**
```gdscript
# @param 1: name of the theme
console.update_theme(themeName)
```
***
* ### Command.new
```gdscript
# @param 1: Name of the function (in the console)
# @param 2: Reference to the CommandRef.new(...) 
# @param 3: Default arguments 
# @param 4: Description
# @param 5: Needed user priviliges

#var command = Command.new(name : String, cmdRef, args : Array, description : String, callRights)
var setThemeCommand = Command.new('setTheme', setThemeRef, [], 'Sets the theme.', ConsoleRights.CallRights.USER)
```
***
* ### new_line
```gdscript
console.new_line()
```
***
* ### append_message (or write)
Writes to the console without adding a new line.
```gdscript
# @param 1: message
# @param 2: clickableMeta, makes the entered text clickable and it will show up in the console line
# @param 3: sendToConsole, can be turned off, e.g. execute commands without showing them in the console
# @param 4: flags 

append_message(message : String, userPrefix = false, messageSignPrefix = false, clickableMeta = false, sendToConsole = true, flags = 0)
```
***
* ### send_message (or write_line)
Writes to the console and appends a new line.
```gdscript
# @param 1: message
# @param 2: clickableMeta, makes the entered text clickable and it will show up in the console line
# @param 3: sendToConsole, can be turned off, e.g. execute commands without showing them in the console
# @param 4: flags 

send_message(message : String, userPrefix = false, messageSignPrefix = false, clickableMeta = false, sendToConsole = true, flags = 0)
```
*** 
* ### append_message_no_event
Raw text and no commands will be executed.
```gdscript
# @param 1: message
# @param 2: clickableMeta, makes the entered text clickable and it will show up in the console line
# @param 3: sendToConsole, can be turned off, e.g. execute commands without showing them in the console
# @param 4: flags 

append_message_no_event(message : String, userPrefix = false, messageSignPrefix = false, clickableMeta = false, sendToConsole = true, flags = 0)
```
***
* ### warn / success / error
Appends new line.
```gdscript
console.warn("This is a warning in yellow")
console.error("This is a error message in red")
console.success("This is a succes message in green")

# additional: [WARNING], [ERROR] or [SUCCESS] appended in log file
```
***
* ### Colors
```gdscript
# Colors for text and user 
#"aqua", "black", "blue", "fuchsia", "gray", "green", "maroon", 
# "purple", "red", "silver", "teal", "white", "yellow"

func _get_color_by_name(colorName : String) -> Color:
	match (colorName):
		"aqua":
			return Color.aqua
		"black":
			return Color.black
		"blue":
			return Color.blue
		"fuchsia":
			return Color.fuchsia
		"gray":
			return Color.gray
		"green":
			return Color.green
		"maroon":
			return Color.maroon
		"purple":
			return Color.purple
		"red":
			return Color.red
		"silver":
			return Color.silver
		"teal":
			return Color.teal
		"white":
			return Color.white
		"yellow":
			return Color.yellow
		_:
			print("couldn't find color %s!" % colorName)
			return Color.pink
```

***
* ### BBCode 
```gdscript
#in "res://console/console.gd"

enum BBCode {
	BOLD = 1,
	ITALICS = 2,
	UNDERLINE = 4,
	CODE = 8,
	CENTER = 16,
	RIGHT = 32,
	FILL = 64,
	INDENT = 128,
	URL = 256
}
```
***
* ### CallRights
Call / user rights
```gdscript
# The higher the number, the higher the privilegs
enum CallRights {
	NONE = 0, # for normal chats, without any commands
	USER = 1,
	TESTER = 2,
	MODERATOR = 3,
	ADMIN = 4,
	DEV = 65535
}

const _CallRights = {
	CallRights.NONE : ["none", "white"], 
	CallRights.USER : ["user", "teal"], 
	CallRights.TESTER : ["tester", "lime"], 
	CallRights.MODERATOR : ["moderator", "fuchsia"], 
	CallRights.ADMIN : ["admin", "maroon"], 
	CallRights.DEV : ["dev", "red"]
}
```


