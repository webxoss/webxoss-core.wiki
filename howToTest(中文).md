## 测试地址

⚡️ [https://test.webxoss.com](https://test.webxoss.com/)

## 测试覆盖

❗️ 测试必须覆盖每一新张卡的每一个效果的每一个条件。 ❗️  
建议按照分身的类型，一次测一种分身。

## 测试方法

打开上面的网址，你可以看到一个标题为「Server」的标签页，它就是我们的服务器啦。  
点击2次 `newClient` 来创建2个客户端。  
(注意，只有通过点击按钮产生的标签页与服务器有通信，刷新页面就相当于掉线了。  
成功与服务器通信，标题会变成 `Client <n>` )  
之后，你就可以用那2个客户端来对战了:v:。

## 用控制台作弊

在服务器(「Server」标签页)中，按`F12`打开控制台。  
(如果遇到`roomManager is not defined`的情况，请确认`console`中允许环境是否为`top`)  
🐞 常用的测试代码：

```javascript
game = roomManager.rooms[0].game; // 获得第一个房间的游戏对象。请在open之后调用。
game.turnPlayer.lrig.level = 4; // 第一个回合就能升到任意等级分身。
game.turnPlayer.enerCharge(12); // 上帝说，要有能量。
game.turnPlayer.draw(5); // 上帝说，要有手牌。
game.turnPlayer.getCard('侍从 T'); // 直接将想要的卡加入手牌。注意卡名要一字不差(建议复制粘贴)。
game.turnPlayer.opponent.putCardToLifeCloth('侍从 T'); // 直接将想要的卡加入生命护甲。`opponent`为取对手。
game.turnPlayer.ignoreLimitingOfArtsAndSpell = true; // 忽略技艺和魔法的限制。(与<虚无阎魔 乌莉丝>冲突)

// 将LRIG废弃区的所有卡返回LRIG卡组。
game.moveCards(game.turnPlayer.lrigTrashZone.cards,game.turnPlayer.lrigDeck);

// 将LRIG废弃区的所有卡放置到LRIG下方，方便作为超越费用。
game.moveCards(game.turnPlayer.lrigTrashZone.cards,game.turnPlayer.lrigZone,{ bottom: true });

// 为回合玩家的所有SIGNI附上魅饰，注意卡组数量要不少于SIGNI数量。
game.turnPlayer.signis.forEach(signi => game.turnPlayer.mainDeck.cards[0].charmTo(signi));
```

在执行这些代码后，服务器不会立即发送信息，请在客户端执行任意操作(比如点击召唤再取消)。

## 定位错误

建议在「Server」打开控制台，点击 `source` 标签，勾选下图按钮：

![Pause on exceptions](http://p1.bpimg.com/567571/727bdb10628957ea.jpg)

当游戏出错的时候，大概记录一下错误，截个图什么的。

## 喵

🐱 