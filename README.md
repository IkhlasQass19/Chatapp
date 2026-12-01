# Chatapp

A Node.js chat server that broadcasts messages, typing indicators and changes to the connected-user list over Socket.IO. Express handles account routes backed by MySQL.

## Source and interface

The [server implementation](server/index.js) contains the socket events and HTTP routes. The [server package](server/package.json) defines the dependencies and startup command. The connected-user list lives in memory and is rebuilt as clients join.

The original React interface is shown below. This checkout stores `client` as a Git commit reference. Reproducing the full browser demo requires the separate client source and a configured MySQL database.

<details>
<summary>Interface screenshots</summary>

![Chatapp interface, view 1](https://github.com/ikhlas1936/Chatapp/assets/129891260/fcded296-80af-46e5-92e6-c2173e2e2cc5)

![Chatapp interface, view 2](https://github.com/ikhlas1936/Chatapp/assets/129891260/1b9c35e5-b31f-4d00-8988-8b9c5ec1b1c0)

![Chatapp interface, view 3](https://github.com/ikhlas1936/Chatapp/assets/129891260/456e442a-af5c-44f3-a201-4de3c95455d8)

</details>
