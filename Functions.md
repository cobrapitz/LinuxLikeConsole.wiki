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
```
***
* ### **update_theme**
```gdscript
# @param 1: name of the theme
console.update_theme("test")
```
***
* ### Command.new
```gdscript
# @param 1: Name of the function (in the console)
# @param 2: Reference to the CommandRef.new(...) 
# @param 3: Default arguments 
# @param 4: Description
# @param 5: Needed user priviliges

var command = Command.new('test_print', printRef, [], 'Custom print.', ConsoleRights.CallRights.USER)

```
***
* ### new_line

***
* ### append_message (or write), 
***
* ### send_message (or write_line), 
*** 
* ### append_message_no_event
```gdscript
# @param 1:
# @param 1:
# @param 1:
# @param 1:
append_message(message : String, clickableMeta = false, sendToConsole = true, flags = 0)
```




