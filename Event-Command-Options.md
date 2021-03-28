⚠️ **Information actual for version 0.2 and above**  

If you want that certain event command (line) can be **executed** only for certain player, actor or game master, you can setup event command starting rules (options) using `Command Options` plugin command _(MZ only)_ or special comment command _(MZ and MV)_.  

PIC_3

⚠️ `Command Options` plugin command or special comment should be **above** event command to which it is applied!  

(Example: we want gain gold for all players)
PIC_4


***

### Execute Modes

- `Virtual` - execute event command on another client directly (with using event ID), any scene (during event too)
- `Common Event` - execute event command on another client as Common event (event ID is unknown), will wait Map Scene and will wait until another event execution is ends  
- `Auto` - default and recommended in most cases, if you don't know how mode better for execute command

⚠️ Some event commands can be executed in `Common Event` or `Virtual` modes  

(For examples see map `Events_via_NetPlugComs` in Alpha NET Z Demo Project)   


***

### Comment commands (alternative)   


### Local Actor Selector Mode  


