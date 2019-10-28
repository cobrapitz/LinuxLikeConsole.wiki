### [1. How To Add Custom Command](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Examples#1-how-to-add-custom-command-1) 
### [2. How To Write To The Console](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Examples#2-how-to-write-to-the-console-1) 
### [3. Different Default Styles Of Messages](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Examples#3-different-default-styles-of-messages-1) 
***

### 1. How To Add Custom Command

```gdscript

# called with /test HELLO
# which then prints: "This is my first message: HELLO"

onready var console = $Console

func _ready():
    var printRef = CommandRef.new(self, "my_print", 1)
    var printCommand = Command.new('test', printRef, 'Custom print.')
    console.add_command(printCommand)

    
func my_print(input : Array):
    print("This is my first message: %s" % input[0]) 
```

***

### 2. How To Write To The Console
```gdscript

console.write_channel("DebugChannel", "This is debug text(indented)", ConsoleFlags.Type.INDENT)
# or
console.write_line_channel(...)

console.write("test", flags)
# or
console.write_line(...)
```

***

### 3. Different Default Styles Of Messages
```gdscript

console.warn("This is a warning in yellow")
console.error("This is a error message in red")
console.success("This is a succes message in green")

# additional: [WARNING], [ERROR] or [SUCCESS] appended in log file
```

***

### 4. How to interact with channels
