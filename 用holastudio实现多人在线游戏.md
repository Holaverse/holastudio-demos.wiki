多人在线游戏是很复杂的，直到最近看到agar.io，原来多人在线游戏也可以这么简单（至少实现一个DEMO不难）。乘过年期间有点空隙，花了两个小时写个DEMO，供用兴趣的朋友参考。

为了简化起见，服务器端完全用[Pomelo](https://github.com/NetEase/pomelo/wiki/Chat%E6%BA%90%E7%A0%81%E4%B8%8B%E8%BD%BD%E4%B8%8E%E5%AE%89%E8%A3%85)的DEMO了。服务器我们不做任何修改，一聊天的消息作为同步游戏状态的载体。

1.先实现登录界面。这个很简单，放三个编辑器，分别用来输入服务器、聊天室和用户名，再放一个按钮用来登录就行了。

![login](https://raw.githubusercontent.com/Holaverse/holastudio-demos/master/pomelo-chat/pomelo_chat_login.png)

```
var hostname = this.win.getValueOf("hostname");
var roomname = this.win.getValueOf("roomname");
var username = this.win.getValueOf("username");

if(!username || !roomname || !hostname) {
    return;
}

var initData = {
    roomname:roomname,
    username:username
};

function onLogin(data) {
    initData.data = data;
    this.openWindow("win-main", null, true, initData);
}

ChatClient.login(hostname, username, roomname, onLogin.bind(this));
```





