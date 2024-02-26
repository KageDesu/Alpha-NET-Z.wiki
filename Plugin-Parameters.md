⚠️ Information actual for version 0.8.2 and above

### Main (connection)

Parameter `Connection`

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_newConnectionViaAnetglobal.png)  

If you don't have own dedicated server, don't change this parameter. Default IP is `anetzglobal.ru` - it's public ANET dedicated server  

If you start dedicated server, you can choose *localhost* from list or type your IP. Also type your Port, if you using another one. Default port is 3034

#### For using HTTPS connection

1. Set option `Is HTTPS (SSL)` to `true`
2. Change port to `3035`

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_httpsConnection.png)  

***

### Game ID

![ANETZ_CustomIDPP](https://user-images.githubusercontent.com/17162746/174848995-1d4fa5be-885a-48a3-8c5f-0ff884402160.png)

Whether the player will be able to connect to your game or not is determined by the Game ID parameter. if it is the same, then the player can enter the room, if not, then not.

The plugin uses default Game ID from System settings. (Database -> System 2)

![MZ_GameID](https://user-images.githubusercontent.com/17162746/174848964-ea9d9f5a-14ba-4a25-905b-4301f7b5cd73.png)

⚠️ But if you using RPG Maker MV or want deploy your game I recommend setup unique game ID for your game in Plugin Parameter
`Custom Game ID` and set `Use Custom Game ID` to `true`  

***

### Host

By default, the one who created the room is the host, and if he turns off the game (or the connection with him is lost), the game stops for everyone. If `End when the host is disconnected?` parameter is set to `false`, the host will be transferred to another player. (⚠️ Experimental )

![Snag_6cc2b27](https://github.com/KageDesu/Alpha-NET-Z/assets/17162746/bc0dc27e-8a04-4136-907a-84f3939a5d99)


***

### Players Settings

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/20.png)  

Parameter `Actors` (default [1, 2, 3, 4])  

This is default actors (from Database) for each player in multiplayer game. Actors count equal is maximum players that can join game room.  

Parameter `Actor selection?` (default *true*)  

Can player select own Actor in room?

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/19.png)  

Parameter `Player Name for Actor` (default *Instead Nickname*)  

Show player network name instead Actor name or nickname?  

![](https://github.com/KageDesu/TestRepo/blob/master/netzwiki/17.png)  

***


### Multiplayer Settings

Parameter `Wait Map Transfer?`   (default is *false*)  

If you set to *true*, players **can't be same time on different maps**. When one player change (transfer to) map he will wait (and sees loading indicator) until another players not transferred on same map (manually or via [shared event](https://github.com/KageDesu/Alpha-NET-Z/wiki/Shared-Events), depends on your game design). **Use responsibly** this parameter only if you know what you do. This can be useful if you create cooperative game with lot of cutscenes or players always should be on same map in your game  

Parameter `Is show network icons?` (default is *true*)

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_showneticonsPP.png)

If *true* you will see special states icons (in menu, in chat, in trade, in battle, ect) above another players.

You can edit icons by editing 📁 `img\Alpha\PlayerStateIcons.png` file  

Parameter `Is Check Ready?`

![ANETZ_PP_CheckReady](https://user-images.githubusercontent.com/17162746/174849471-e737dd79-f9af-45dd-a820-a27c8fa3f8a2.png)

If *true* each player should click `Ready` button before host can starts game room.

Parameter `Is Encounters is Global?`

![ANETZ_PP_MapEncounters](https://user-images.githubusercontent.com/17162746/174849721-179db841-9591-4fb6-9de7-c1efb7db1fcb.png)

If *true* Map Encounters battles will starts for all players on same map. _(player should be outside event process and on Map Scene)_

***


### Multiplayer Game

Parameter `Global Data`

Allows you set variables and switches that **be shared between all players**. When any player (client) change value of any of this variable or switch, changes automatically will be synchronize between all players. You don't need manually sync changes via [event command options](https://github.com/KageDesu/Alpha-NET-Z/wiki/Event-Command-Options)  

### Network menu option

You can disable `Network` menu option from Title Screen menu by turn OFF parameter `Add Network command`  
 
![Snag_6ce2002](https://github.com/KageDesu/Alpha-NET-Z/assets/17162746/5d30a126-5a4d-4e63-a057-1f875dc692de)


