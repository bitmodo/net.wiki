```c
enum ENetSide;
```
This enum represents the side of a socket.
The possible values are as follows:
 * `CLIENT` - The client side of the socket
 * `SERVER` - The server side of the socket

This enum is used to specify how the socket should be setup.
For example, for servers, the socket should bind then listen, when starting, whereas it should connect for clients.
