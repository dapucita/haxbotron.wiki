# Room Create Internal API Parameter Types
Type Information about [Internal API for create new game room](https://github.com/dapucita/haxbotron/wiki/Core-Server-Internal-API-Specification#-create-new-game-room).

## Request Body Parameters
```js
{
    _LaunchDate: Date;
    _RUID: String;
    _config: RoomConfig;
    settings: RoomSettings;
    rules: GameRule;
}
```

### RoomConfig Type
```js
{
    roomName: String
    playerName: String
    password?: String
    maxPlayers: Number
    public: Boolean
    token: String
    noPlayer: Boolean
    geo?: {
        code: String
        lat: Number
        lon: Number
    }
}
```

### RoomSettings Type
```js
{
    maliciousBehaviourBanCriterion: Number

    banVoteEnable: Boolean
    banVoteBanMillisecs: Number
    banVoteAllowMinimum: Number
    banVoteExecuteMinimum: Number

    afkCountLimit: Number

    afkCommandAutoKick: Boolean
    afkCommandAutoKickAllowMillisecs: Number

    chatFiltering: Boolean

    antiJoinFlood: Boolean
    joinFloodAllowLimitation: Number
    joinFloodIntervalMillisecs: Number
    joinFloodBanMillisecs: Number

    antiChatFlood: Boolean
    chatFloodCriterion: Number

    antiOgFlood: Boolean
    ogFloodCriterion: Number
    ogFloodBanMillisecs: Number

    antiBanNoPermission: Boolean
    banNoPermissionBanMillisecs: Number

    antiInsufficientStartAbusing: Boolean
    insufficientStartAllowLimitation: Number
    insufficientStartAbusingBanMillisecs: Number

    antiPlayerKickAbusing: Boolean
    playerKickAllowLimitation: Number
    playerKickIntervalMillisecs: Number
    playerKickAbusingBanMillisecs: Number

    antiAFKFlood: Boolean
    antiAFKAbusing: Boolean

    antiMuteAbusing: Boolean
    muteAllowIntervalMillisec : Number
    muteDefaultMillisecs: Number

    antiGameAbscond: Boolean
    gameAbscondBanMillisecs: Number
    gameAbscondRatingPenalty: Number

    rerollWinStreak: Boolean
    rerollWinstreakCriterion: Number

    guaranteePlayingTime: Boolean
    guaranteedPlayingTimeSeconds: Number

    avatarOverridingByTier: Boolean
}
```

### GameRule Type
```js
{
    ruleName: String
    ruleDescription: String 
    requisite: {
        minimumPlayers: Number
        eachTeamPlayers: Number
        timeLimit: Number
        scoreLimit: Number
        teamLock: Boolean
    }
    autoAdmin: Boolean
    autoOperating: Boolean
    statsRecord: Boolean
    defaultMapName: String
    readyMapName: String
    customJSONOptions?: String
}