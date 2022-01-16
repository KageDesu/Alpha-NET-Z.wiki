⚠️ Information actual for version 0.7 and above  
⚠️ Only `Alpha NET Z PRO` feature

### Activate In-Game Player Menu

For activate player menu you should click on another player by **right mouse button**  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_openPlayerMenu.gif)

For disable menu, set `In-Game Player Menu` parameter to `false`  

⚠️ If another player starts moving, menu will be closed automatically  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_closePlayerMenuInMoving.gif)

⚠️ _In-Game Player Menu will be have more options and parameter (visual configuration) with future updates_

***

### Editing default commands

Player menu have a group of default commands, you can edit them (change text or hide at all)  

You can configurate default command for menu via Plugin Parameters. `In-Game Player Menu` -> `Default Commands`  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_customCommandPP.png)


***

### Add custom (user) commands

You can add own commands, see parameter `Custom Commands`  
Custom commands will be after deafult commands in menu  
**Each command can start specified Common Event**

Default and Used command have a set of options, see command parameters  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_customCommandPP2.png)

***

### Script calls for default commands

You can call default player menu commands using script call: `nAPI.callPlayerMenuAction(ACTION, ACTOR_ID)`  

Where:  
* `ACTION` - one of default action (constants) 
> trade  
> follow  
> status  

* `ACTOR_ID` - another player (to trade with) actor Id 

_You can get another player Actor ID also by [nAPI script calls](https://github.com/KageDesu/Alpha-NET-Z/wiki/Script-calls-User-API#for-developers)_

Example:
```js
nAPI.callPlayerMenuAction('trade', 1); // Starts trade with player who selected Reid (ID == 1)
nAPI.callPlayerMenuAction('follow', 2); // Starts follow player who selected Priscilla (ID == 2)
```

