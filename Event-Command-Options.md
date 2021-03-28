⚠️ **Information actual for version 0.2 and above**  

If you want that certain event command (line) can be **executed** only for certain player (don't matter who starts event), actor or game master, you can setup event command starting rules (options) using `Command Options` plugin command _(MZ only)_ or special comment command _(MZ and MV)_.  

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/3.png)

⚠️ `Command Options` plugin command or special comment should be **above** event command to which it is applied!  

(Example: we want gain gold for all players)
![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/4.png)


***

### Execute Modes

- `Virtual` - execute event command on another client directly (with using event ID), any scene (during event too)
- `Common Event` - execute event command on another client as Common event (event ID is unknown), will wait Map Scene and will wait until another event execution is ends  
- `Auto` - default and recommended in most cases, if you don't know how mode better for execute command

⚠️ Some event commands can be executed in `Common Event` or `Virtual` modes  

(For examples see map `Events_via_NetPlugComs` in Alpha NET Z Demo Project)   


***

### Comment commands (alternative)   

Alternative way to setup event command options is using `special comment command`   

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/5.png)   

**Command:** `N`  
**Arguments:**  
Selector (who can start):
- all
- master
- !master
- forActors ID, ID, ID...
- !forActors ID, ID, ID...
- !me

Scope: _(by default is same map)_ 
- world  

Execute Mode: _(by default is Auto)_
- virtual
- common

Example: `N all virtual`, `N !me world common`, `N forActors 1, 3`

(For examples see map `Events_via_NetComments` in Alpha NET Z Demo Project)   



### Local Actor Selector Mode  

⚠️ Use this command responsibly or it's can break game :)  

Comment commands: `N localActor`, `N localActor end`   

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/8.png)  
In events commands where you should select certain actor _(like Change HP, Change Level, Change Skill, Change Class, etc...)_ you can set `Local Actor` mode that mean's - not matter what Actor (ID) you select in command, changes will be applied to current player (who starts event) Actor.  

⚠️ If event command have selector `Entire Party`, don't use `N localActor`, select `Entire Party` - it's will affects in same way   
![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/9.png)  

If only certain Actor select, then use `N localActor` and better after command use `N localActor end`  
![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/7.png)  


Example: Change name for current player Actor _(don't matter what Actor player choose before)_   

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/6.png)  




