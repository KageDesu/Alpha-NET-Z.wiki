⚠️ Information actual for version 0.3 and above

**Battle Processing** event command by default always starts local battle for one player only.  
For allow another players join battle you should create **Shared battle**. You can start same battle (local or shared) for all player on map in same time by using [Event Command Options](https://github.com/KageDesu/Alpha-NET-Z/wiki/Event-Command-Options)  

### Shared Battle

For allow other players join battle, you should call plugin command `Set Shared Battle` before **Battle Processing** event command and specify battle unique ID.  

**Plugin command for MV:** SetSharedBattle ID  

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/12.png)

### Examples

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/11.png)

Open map **Tests\Battle** in Demo Project for check battle examples  

Also you can watch [this](https://youtu.be/EUiAnurKRq0) video  