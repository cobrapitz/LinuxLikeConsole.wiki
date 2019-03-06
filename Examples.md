### [1. How To Add Custom Command](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Examples#1-how-to-add-custom-command-1) 
### [2. How To Add Custom Theme](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Examples#2-how-to-add-custom-theme) 

***

### 1. How To Add Custom Command

```gdscript
#short version

const CommandRef = preload("res://console/command_ref.gd")
const Console = preload("res://console/console.tscn")

onready var testConsole = $console


func _ready():
    var printRef = CommandRef.new(self, "my_print", CommandRef.COMMAND_REF_TYPE.FUNC, 1)
    var printCommand = Command.new('test_print', printRef, [], 'Custom print.', ConsoleRights.CallRights.USER)
    testConsole.add_command(printCommand)

    
func my_print(input : Array):
    print("This is my first message: %s" % input[0]) 
```

***

### 2. How To Add Custom Theme
```gdscript
#func add_theme( ... )
# @param 1: themeName 
# @param 2: titleBarColor
# @param 3: backgroundColor 
# @param 4: lineEditColor
# @param 5: textColor 
# @param 6: buttonColor
# @param 7: roundedTitleBar (edged or round)
testConsole.add_theme("test", Color.black, Color.azure, Color.white, Color.pink, Color.purple, true)
testConsole.update_theme("test")
```
