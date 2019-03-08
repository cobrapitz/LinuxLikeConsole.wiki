## List of all default built-in commands


***
[man](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#man-command)

[help](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#help)

[helpAll](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#helpAll)

[exit](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#exit)

[clear](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#clear)

[++](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#-h-w)

[--](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#---h-w)

[setCommandSign](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setCommandSign)

[toggleShowEditLine](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#toggleShowEditLine)

[setUserMessageSign](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setUserMessageSign)

[toggleNewLineAfterCommand](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#toggleNewLineAfterCommand)

[toggleWindowDrag](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#toggleWindowDrag)

[setTheme](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setTheme)

[setDock](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setDock)

[setDefaultTextColor](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setDefaultTextColor)

[alias](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#alias)

[toggleTitlebar (v1.1)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#toggleTitlebar)

[setConsoleSize (v1.1)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setconsolesize-h-w)

[showDefaultCommands (v2.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#helpdefault--showdefaultcommands)

[helpDefault (v2.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#helpdefault--showdefaultcommands)

[setUserColor (v2.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setusercolor-colorname)
***




***
* #### man [command]
Shows description for the [command] and prints how many arguments are needed.
***
* #### help
Shows all user defined commands.
***
* #### helpAll
Shows all commands.
***
* #### exit
Closes the console.
***
* #### clear
Clears the console.
***
* #### ++ [h] [w]
Doubles the size of the window.
possible arguments: 'w' (width) or 'h' (height) or both or none (default 'w')
***
* #### -- [h] [w]
Halves the size of the window.
possible arguments: 'w' (width) or 'h' (height) or both or none (default 'w')
***
* #### setCommandSign
Sets new command sign. (default: '/')
***
* #### toggleShowEditLine
Do(n't) display lineEdit background. (user input line)
***
* #### setUserMessageSign
(...)
***
* #### toggleNewLineAfterCommand
***
* #### toggleWindowDrag
Whether the console is draggable with mouse or not.
***
* #### setTheme
Sets the theme by name.
***
* #### setDock
Sets how the console is 'docked'.
(default: left, right, top, bottom, full_screen, custom)
***
* #### setDefaultTextColor
***
* #### alias
Sets different name for existing commands.
example: 
```
/alias helpTheMan man help
```
Copies 'man' and adds command 'helpTheMan' with default argument help.

Which can be called by
```
/helpTheMan 
```
Prints the description for 'help' (/man help)
***
* #### toggleTitlebar
Toggles the titlebar.
***
* #### setConsoleSize [h] [w]
Sets the console size.
***
* #### helpDefault / showDefaultCommands
Sets the console size.
***
* #### setUserColor [colorName]
"aqua", "black", "blue", "fuchsia", "gray", "green", "maroon", "purple", "red", "silver", "teal", "white", "yellow"
Sets the console size.
***

