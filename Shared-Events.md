⚠️ Information actual for version 0.4 and above  

**Shared events** - it's *global events* that's starts for all players (on same map) in same time. This events is good for creating cutscenes.  

For set event as **Shared event** choose in plugin command [**Event Options**](https://github.com/KageDesu/Alpha-NET-Z/wiki/Event-Start-Options) Shared Mode `Strict` or `Optional`  

![](https://raw.githubusercontent.com/KageDesu/TestRepo/master/netzwiki/21.png)


### Strict Mode

When player starts **Shared event** he should wait (game is freeze) until another players (on same map) will be free (not in menu or another event) for starts same event (automatically) too.  

### Optional Mode

When player start **Shared event** he can cancel waiting another players (<kbd>ESC</kbd> key by default)   
*(but only on start, not on `N wait` command during event)*

![](https://raw.githubusercontent.com/KageDesu/TestRepo/master/netzwiki/23.png)



***


### Event certain command line synchronization  

For wait (synchronize) all players on same position (line) in event, use comment: `N wait` before event command  

![](https://raw.githubusercontent.com/KageDesu/TestRepo/master/netzwiki/22.png)

### Choices in shared event

By default in **Show Choices** event command all players can make own choice. Use responsibly, can break event commands line synchronization.

![](https://raw.githubusercontent.com/KageDesu/TestRepo/master/netzwiki/25.png)

If you want that only one player *(event master, who starts shared event)* can make choice, you should put comment command `N choicesForMaster` before **Show Choices**  

![](https://raw.githubusercontent.com/KageDesu/TestRepo/master/netzwiki/244.png)


This is better if after choice you want keep synchronized event execution with `N wait`  

***

⚠️ Examples you can find on map `SharedEvents` in **Demo Project**  