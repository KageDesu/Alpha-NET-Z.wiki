⚠️ Information actual for version 0.7 and above  
⚠️ Only `Alpha NET Z PRO` feature

### Activate In-Game Chat

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/Chat%20window.png)

See Plugin Parameter `In-Game Chat?`

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/Chat%20PP.png)

⚠️ _Chat will be have more options and parameter (visual configuration) with future updates_


***

### Using chat in game

For open\close or write message use keys from Plugin Parameters: `Chat Key`, `Say Key`  

When you press `Say Key` will be opened new scene with text input field

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/Chat%20Input.png)

Since version 0.7 you can click (touch) on chat window to open text input field scene    

You can disable this option by editing plugin parameter `Click to Say`  
![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_chatClickPP.png)


You can select channel before send message:
- `All` - message will be sended to all players
- `Map` - message will be sended only for players on same map  

You can use message control-characters (\V, \C, \{, ...) in chat messages

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/Chat%20ext%20chars.png)

Chat window can **be dragged by mouse**.  

_Click on window header and hold until window will be transparent, then you can drag window._

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_6_ChatDragging.gif)

⚠️ Chat not have scrolling  

***

### Control chat in game via Script Calls

Script calls list:

* nAPI.isChatWindowOpened(); - returns true or false, use in condition statement
* nAPI.moveChatWindow(X,Y); - X, Y screen coordinates in pixels
* nAPI.openChatWindow();
* nAPI.closeChatWindow();
* nAPI.writeInChat("message", isGlobal:true|false);

Example:
> nAPI.writeInChat("Hello for me", false); - message to current player (client)  
> nAPI.writeInChat("Hello for all", true); - message to all players in game


_In Demo Project, on map ID 12  `nAPI (script calls)` you can find Event (ID 5) with script calls examples_

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/Chat%20example.png)

