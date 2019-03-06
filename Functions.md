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
testConsole.add_theme("test", Color.black, Color.azure, Color.white, Color.pink, Color.purple, true)
# testConsole.add_theme(themeName : String, \ 
#       titleBarColor, backgroundColor, lineEditColor, textColor, buttonColor, roundedTitleBar : bool)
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

var printRef = CommandRef.new(self, "my_print", CommandRef.COMMAND_REF_TYPE.FUNC, 1)
#var printRef = CommandRef.new(obj, ref : String, type, argsExpected)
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

var command = Command.new(name : String, cmdRef, args : Array, description : String, callRights)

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

append_message(message : String, clickableMeta = false, sendToConsole = true, flags = 0)
```
***
* ### send_message (or write_line)
Writes to the console and appends a new line.
```gdscript
# @param 1: message
# @param 2: clickableMeta, makes the entered text clickable and it will show up in the console line
# @param 3: sendToConsole, can be turned off, e.g. execute commands without showing them in the console
# @param 4: flags 

send_message(message : String, clickableMeta = false, sendToConsole = true, flags = 0)
```
*** 
* ### append_message_no_event
Raw text and no commands will be executed.
```gdscript
# @param 1: message
# @param 2: clickableMeta, makes the entered text clickable and it will show up in the console line
# @param 3: sendToConsole, can be turned off, e.g. execute commands without showing them in the console
# @param 4: flags 

append_message_no_event(message : String, clickableMeta = false, sendToConsole = true, flags = 0)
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
	USER = 1,
	TESTER = 2,
	MODERATOR = 3,
	ADMIN = 4,
	DEV = 65535
}

const _CallRights = {
	CallRights.USER : "user",
	CallRights.TESTER : "tester",
	CallRights.MODERATOR : "moderator",
	CallRights.ADMIN : "admin",
	CallRights.DEV : "dev"
}
```

