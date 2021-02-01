# Core Server Internal Websocket Protocol Specification
**The internal websocket should not be used outside the server.**

JWT token(cookie) and admin account(user.username) information will be delivered when connection is established.

|Path|Description|
|--|--|
|/ws|Websocket protocol|

***

## 🖧 Handshake
`JWT token` will be inserted in `access_token` field via the `http-only` cookie.

## 📃 Log Event from Server
|Event Name|Description|Content|
|--|--|--|
|log|Log message from game rooms|JSON|

|Property|Type|Description|
|--|--|--|
|ruid|string|identify which room the message came from|
|message|string|log message|

