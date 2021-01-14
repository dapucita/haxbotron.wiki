# DB Server REST API
|API Version|Root URL|Description|
|--|--|--|
|v1|/api/v1/:ruid|`:ruid` means room unique identifier.|

### PlayerModel Type
|Name|Type|Description|
|--|--|--|
|auth|string||
|conn|string||
|name|string||
|rating|number||
|totals|number||
|disconns|number||
|wins|number||
|goals|number||
|assists|number||
|ogs|number||
|losePoints|number||
|balltouch|number||
|passed|number||
|mute|boolean||
|muteExpire|number||
|rejoinCount|number||
|joinDate|number||
|leftDate|number||
|malActCount|number||

***

## Player
### ⛹️ Create Player
#### Request
|Method|Request URL|Description|
|--|--|--|
|POST|/player/|register new player.|

#### Request Body
|Type|Description|Required|
|--|--|--|
|PlayerModel||Yes|

#### Response
|Status|Body|Description|
|--|--|--|
|204|||
|400|error||

### ⛹️ Read Players
#### Request
|Method|Request URL|Description|
|--|--|--|
|GET|/player/|get all players list.|

#### Request Body
|Type|Description|Required|
|--|--|--|

#### Response
|Status|Body|Description|
|--|--|--|
|200|PlayerModel[]||
|404|error||

### ⛹️ Read Player
#### Request
|Method|Request URL|Description|
|--|--|--|
|GET|/player/:auth|read player `:auth`|

#### Request Body
|Key|Type|Description|Required|
|--|--|--|--|

#### Response
|Status|Body|Description|
|--|--|--|
|200|PlayerModel||
|404|error||

### ⛹️ Update Player
#### Request
|Method|Request URL|Description|
|--|--|--|
|PUT|/player/:auth|update player `:auth`|

#### Request Body
|Type|Description|Required|
|--|--|--|
|PlayerModel||Yes|

#### Response
|Status|Body|Description|
|--|--|--|
|204|||
|404|error||

### ⛹️ Delete Player
#### Request
|Method|Request URL|Description|
|--|--|--|
|DELETE|/player/:auth|delte player `:auth`|

#### Request Body
|Type|Description|Required|
|--|--|--|

#### Response
|Status|Body|Description|
|--|--|--|
|204|||
|404|error||


