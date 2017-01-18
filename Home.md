Welcome to the websocket wiki!  
遇到的问题：  
采用的 [socket.io](http://socket.io/docs/#sending-and-getting-data-(acknowledgements)) 做客户端，提交给服务端的请求是poll的  
[解决方法](http://www.cnblogs.com/skylar/p/nodejs-websocket.html)
```
var onOpen = function() {
                console.log("Socket opened.");
                socket.send("Hi, Server!");
            },
            onClose = function() {
                console.log("Socket closed.");
            },
            onMessage = function(data) {
                console.log("We get signal:");
                console.log(data);
            },
            onError = function() {
                console.log("We got an error.");
            },
            socket = new WebSocket("ws://127.0.0.1:8080/");
        socket.onopen = onOpen;
        socket.onclose = onClose;
        socket.onerror = onError;
        socket.onmessage = onMessage;
```