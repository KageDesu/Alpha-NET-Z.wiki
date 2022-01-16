⚠️ Information actual for version 0.7 and above  
⚠️ Only `Alpha NET Z PRO` feature

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_tradeExample.png)

### How start trade with another player

#### Via Player Menu

Open [another player menu](https://github.com/KageDesu/Alpha-NET-Z/wiki/In-Game-Player-Menu) and select default option `Trade`  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_startTradePMO.png)

#### Via Script call

Call script call: `nAPI.callPlayerMenuAction('trade', ACTOR_ID);`  
Where: `ACTOR_ID` - another player (to trade with) actor Id  
_You can get another player Actor ID also by [nAPI script calls](https://github.com/KageDesu/Alpha-NET-Z/wiki/Script-calls-User-API#for-developers)_

Example:
```js
nAPI.callPlayerMenuAction('trade', 1); // Starts trade with player who selected Reid (ID == 1)
```

***

### Trade Request

By default when you want trade with another player he will receive request from you  

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_TradeRequestModal.png)

You can turn off or configurate request window in plugin parameters, see parameter `Trade settings`

![](https://github.com/KageDesu/TestRepo/blob/master/ANETZWiki/NETZ_tradeConfirmWindowPP.png)

For disable request (trade will starts immediately) set plugin parameter `Is need trade confirm` to **false**  


***

⚠️ _In-Game Trade system will be have more options and parameter (visual configuration) with future updates_
