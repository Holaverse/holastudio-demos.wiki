用hola studio实现微信风格的聊天软件。
---------------------------------------------

为了简化起见，服务器端完全用[socket.io](https://github.com/socketio/socket.io)的DEMO了。

1.先实现登录界面。这个很简单，放两个编辑器，分别用来输入服务器和用户名，放一个按钮用来登录就行了。

![login](https://raw.githubusercontent.com/drawapp8/holastudio-demos/master/websocket-chat/login.png)

登录的实现代码：
```
var username = this.win.getValueOf("username");
var servername = this.win.getValueOf("servername");

if(!username || !servername) {
    return;
}

var socket = io(servername);
var initData = {
    socket:socket,
    username:username
}

socket.emit('add user', username);
this.openWindow("chat", null, true, initData);

```

2.聊天界面

![chat](https://raw.githubusercontent.com/drawapp8/holastudio-demos/master/websocket-chat/chat.png)
