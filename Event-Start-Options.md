⚠️ **Information actual for version 0.2 and above**  

If you want that certain event can be started only by certain player, actor or game master, you can setup event starting rules (options) using `Event Options` plugin command _(MZ only)_ or special comment command _(MZ and MV)_.

⚠️ `Event Options` plugin command or special comment should be **first** event command!  

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/1.png)

_All parameters in plugin command have descriptions_  

Also, with event starting options you can `lock event` or set it as [Shared event](https://github.com/KageDesu/Alpha-NET-Z/wiki/Shared-Events)  

**Lock Event** - when some player starts locked event, nobody else can't start this event in same time (while it started by another player)  


***


Alternative way to setup starting rules for event is using `special comment command`  

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/2.png)

**Command:** `N start`  
**Arguments:**  
Selector (who can start):
- all
- master
- !master
- forActors ID, ID, ID...
- !forActors ID, ID, ID...

Lock Event?  
-lock

Shared Mode (see [Shared event](https://github.com/KageDesu/Alpha-NET-Z/wiki/Shared-Events))  
-shared
-shared optional

Example: `N start all shared optional`, `N start forActors 1, 2 lock`

(For examples see map `Events_via_NetComments` in Alpha NET Z Demo Project)   



***



