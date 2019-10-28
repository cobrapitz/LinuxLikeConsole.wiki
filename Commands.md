## List of all default built-in commands


***
[man](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#man-command)

[help](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#help)

[helpAll](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#helpAll)

[exit](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#exit)

[clear](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#clear)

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

[setUserColor (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#setusercolor-color-code-rrggbb)

[tree (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#tree)

[cd (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#cd)

[set (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#set)

[get (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#get)

[has (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#has)

[pwd (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#pwd)

[ls (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#ls)

[addChild (v3.0)](https://github.com/cobrapitz/LinuxLikeConsole/wiki/Commands#addChild)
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
Shows the default commands.
***
* #### setUserColor [color code #rrggbb]
***
***
* #### ls
Shows children.
***
***
* #### cd
Change current node.
***
***
* #### pwd
Shows current directory path. (= node.get_path())
***
***
* #### tree
Shows the !whole! tree beginning by current node. (Colors for Control/Spatial/Node2D/Other)
***
***
* #### addChild
Loads and adds a scene to the current node or given node.
***
***
* #### get
Get method of nodes, prints value of node variable or null if it doesn't exist.
***
***
* #### set
Like the set method that every node has, let's u edit the value (only float/int/string supported).
***
***
* #### has
True if the node has the variable.
***