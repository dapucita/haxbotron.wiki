# Properties of `Player` Object
`Player` class implements `PlayerObject`. See also [source code](https://github.com/dapucita/haxbotron/blob/master/core/game/model/GameObject/Player.ts).
```js
{
    id: number
    name: string
    auth: string
    conn: string
    admin: boolean
    team: number
    position: { x: number y: number }
    matchRecord: PlayerMatchRecord
    stats: PlayerStats
    permissions: PlayerPermissions
    afktrace: PlayerAfkTrace
    entrytime: PlayerEntryTime
    voteTarget: number
    voteGet: number
}
```

***

## PlayerMatchRecord Type
```js
    goals: number
    assists: number
    ogs: number
    losePoints: number
    balltouch: number
    passed: number
    factorK: number
```

## PlayerStats
```js
{
    rating: number
    totals: number
    disconns: number
    wins: number
    goals: number
    assists: number
    ogs: number
    losePoints: number
    balltouch: number
    passed: number
}
```

## PlayerPermissions
```js
{
    mute: boolean
    muteExpire: number
    afkmode: boolean
    afkreason: string
    afkdate: number
    malActCount: number
    superadmin: boolean
}
```

## PlayerAfkTrace
```js
{
    exemption: boolean
    count: number
}
```

## PlayerEntryTime
```js
{
    rejoinCount: number
    joinDate: number
    leftDate: number
    matchEntryTime: number
}
```