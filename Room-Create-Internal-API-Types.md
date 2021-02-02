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
    HElo: HEloRating;
}
```


***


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

    nicknameLengthLimit : Number
    chatLengthLimit : Number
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
```

### HEloRating Type
```js
{
    factor: {
        placement_match_chances: Number
        factor_k_placement: Number
        factor_k_normal: Number
        factor_k_replace: Number
    }
    tier: {
        class_tier_1: Number
        class_tier_2: Number
        class_tier_3: Number
        class_tier_4: Number
        class_tier_5: Number
        class_tier_6: Number
        class_tier_7: Number
        class_tier_8: Number
        class_tier_9: Number
    }
    avatar: {
        avatar_unknown: String
        avatar_tier_new: String
        avatar_tier_1: String
        avatar_tier_2: String
        avatar_tier_3: String
        avatar_tier_4: String
        avatar_tier_5: String
        avatar_tier_6: String
        avatar_tier_7: String
        avatar_tier_8: String
        avatar_tier_9: String
    }
}
```