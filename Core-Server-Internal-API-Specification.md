# Core Server Internal API Specification
**The internal API should not be used outside the server.**

`JWT token`(`cookie`) and admin account(`user.username`) information will be delivered when server networking.

|API Version|Root URL|Description|
|--|--|--|
|v1|/api/v1/init|Init Configuration APIs|
|v1|/api/v1/auth|JWT Auth APIs|
|v1|/api/v1/room|Control Room APIs|

## 🌱 Init Configuration APIs
These APIs are used for initial configuration when the Core Server first runs.

### 🌱 Check if initialised
#### Request
|Method|Request URL|Description|
|--|--|--|
|GET|/|Check if initialised|

#### Response
|Status|Body|Description|
|--|--|--|
|204||initialised already|
|404||not initialised yet (need for)|

#### Result
`404` status code will be returned if initial configuration is need.

### 🌱 Initial configuration
#### Request
|Method|Request URL|Description|
|--|--|--|
|POST|/|Init the server|

#### Request Body
|Type|Description|Required|
|--|--|--|
|username|Plain text|Yes|
|password|Plain text with 3-20 alphanum characters (not encrypted yet)|Yes|

#### Response
|Status|Body|Description|
|--|--|--|
|201||Configuration succeeded|
|400||Configuration scheme is unfulfilled|
|405||Already done|

#### Result
After configuration succeeded, new admin account will be created.


## 🔑 JWT Auth APIs
These APIs are used to authenticate internal APIs. These manage and validate `JWT token`.

### 🔑 Login
#### Request
|Method|Request URL|Description|
|--|--|--|
|POST|/|Login to admin account|

#### Request Body
|Type|Description|Required|
|--|--|--|
|username|Plain text|Yes|
|password|Plain text with 3-20 alphanum characters (not encrypted yet)|Yes|

#### Response
|Status|Body|Description|
|--|--|--|
|201||Login succeeded|
|401||Login failed|
|501||Server errors|

#### Result
After login succeeded, `JWT token` will be insterted into `cookie`. (`maxAge`: 7d)

### 🔑 Logout
#### Request
|Method|Request URL|Description|
|--|--|--|
|DELETE|/|Logout from admin account|

#### Response
|Status|Body|Description|
|--|--|--|
|204||Logout succeeded|

#### Result
After logout succeeded, the `cookie` will be reset.

### 🔑 Check if authorized
#### Request
|Method|Request URL|Description|
|--|--|--|
|GET|/|Check if loginned|

#### Response
|Status|Body|Description|
|--|--|--|
|200|`user.username`|accepted|
|401||rejected|

#### Result
After verified, `username` field in the `user` object from `JWT token` will be returned.

## 📦 Control Room APIs
These APIs are used to manage and control the game rooms.

### 📦 Create new game room
#### Request
|Method|Request URL|Description|
|--|--|--|
|POST|/|Create new game room|

#### Request Body
|Type|Description|Required|
|--|--|--|

#### Response
|Status|Body|Description|
|--|--|--|

#### Result
New room will be created if same `ruid` doesn't exist already.

### 📦 Close the game room
#### Request
|Method|Request URL|Description|
|--|--|--|
|DELEET|/|Close the game room|

### 📦 Get a list of exist game rooms
#### Request
|Method|Request URL|Description|
|--|--|--|
|GET|/|Get all list of exist game rooms|
