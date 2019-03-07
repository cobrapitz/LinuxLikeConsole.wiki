# Changelog

## [v1.1.1 (newest)](https://github.com/cobrapitz/LinuxLikeConsole/tree/v1.1.1)
***
* fixed titlebar not showing

***
## [v1.1](https://github.com/cobrapitz/LinuxLikeConsole/tree/v1.1)
***
* Titlebar can be toggled
    * changed some dockings to not show the titlebar
* Added new 'slide_in_console_2', that slides in from top
* Additional commands
    * toggleTitlebar
    * setConsoleSize [w] [h]
* Additional way to write to console
   * with new line: write_line (changed from writeLine), send_message
   * no new line: write, append_message 
* Removed '**next_message_history**' and '**previous_message_history**' from export vars
* User name and rights added (error message when not sufficient rights for command)
```gdscript
# the higher the value, the higher the priviliges
enum CallRights {
	USER = 1, # default user right
	TESTER = 2,
	MODERATOR = 3,
	ADMIN = 4,
	DEV = 65535
}
```
### Usage
```gdscript
const CommandRef = preload("res://console/command_ref.gd")
const Console = preload("res://console/console.tscn")
const ConsoleRights = preload("res://console/console_rights.gd")

onready var testConsole = $console

func _ready():
	var printRef = CommandRef.new(self, "my_print", CommandRef.COMMAND_REF_TYPE.FUNC, 1)
	var printCommand = Command.new('test_print', printRef, [], 'Custom print.', \
                         ConsoleRights.CallRights.USER) # <----------  
	testConsole.add_command(printCommand)
	
	testConsole.add_theme("test", Color.black, Color.azure, Color.white, Color.pink, Color.purple, true)

func my_print(input : Array):
	print("This is my first message: %s" % message[0] )

```


***
## [v1.0](https://github.com/cobrapitz/LinuxLikeConsole/tree/v1.0)
***