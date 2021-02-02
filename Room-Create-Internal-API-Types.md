# Room Create Internal API Parameter Types
Type Information about [Internal API for create new game room](https://github.com/dapucita/haxbotron/wiki/Core-Server-Internal-API-Specification#-create-new-game-room).

See also [Available built in maps name tags](https://github.com/dapucita/haxbotron/wiki/Available-built-in-maps-name-tags).

## Request Body Parameters
```js
{
    ruid: String;
    _config: RoomConfig;
    settings: RoomSettings;
    rules: GameRule;
    helo: HEloRating;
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

***

# Recommended Configurations
```json
{
  "settings": {
    "maliciousBehaviourBanCriterion": 20,
    "banVoteEnable": true,
    "banVoteBanMillisecs": 1800000,
    "banVoteAllowMinimum": 10,
    "banVoteExecuteMinimum": 7,
    "afkCountLimit": 3,
    "afkCommandAutoKick": true,
    "afkCommandAutoKickAllowMillisecs": 120000,
    "chatFiltering": true,
    "antiJoinFlood": true,
    "joinFloodAllowLimitation": 2,
    "joinFloodIntervalMillisecs": 30000,
    "joinFloodBanMillisecs": 300000,
    "antiChatFlood": true,
    "chatFloodCriterion": 5,
    "antiOgFlood": true,
    "ogFloodCriterion": 2,
    "ogFloodBanMillisecs": 300000,
    "antiBanNoPermission": true,
    "banNoPermissionBanMillisecs": 30000,
    "antiInsufficientStartAbusing": true,
    "insufficientStartAllowLimitation": 3,
    "insufficientStartAbusingBanMillisecs": 300000,
    "antiPlayerKickAbusing": true,
    "playerKickAllowLimitation": 2,
    "playerKickIntervalMillisecs": 30000,
    "playerKickAbusingBanMillisecs": 300000,
    "antiAFKFlood": true,
    "antiAFKAbusing": true,
    "antiMuteAbusing": true,
    "muteAllowIntervalMillisecs": 180000,
    "muteDefaultMillisecs": 180000,
    "antiGameAbscond": true,
    "gameAbscondBanMillisecs": 300000,
    "gameAbscondRatingPenalty": 10,
    "rerollWinStreak": true,
    "rerollWinstreakCriterion": 5,
    "guaranteePlayingTime": true,
    "guaranteedPlayingTimeSeconds": 20,
    "avatarOverridingByTier": true,
    "nicknameLengthLimit": 12,
    "chatLengthLimit": 80
  },
  "rules": {
    "ruleName": "Auto Relay",
    "ruleDescription": "default game rule by haxbotron",
    "requisite": {
      "minimumPlayers": 8,
      "eachTeamPlayers": 4,
      "timeLimit": 3,
      "scoreLimit": 3,
      "teamLock": true
    },
    "autoAdmin": false,
    "autoOperating": true,
    "statsRecord": true,
    "defaultMapName": "gbhothuge",
    "readyMapName": "gbtraining"
  },
  "helo": {
    "factor": {
      "placement_match_chances": 10,
      "factor_k_placement": 50,
      "factor_k_normal": 30,
      "factor_k_replace": 10
    },
    "tier": {
      "class_tier_1": 500,
      "class_tier_2": 700,
      "class_tier_3": 800,
      "class_tier_4": 900,
      "class_tier_5": 1000,
      "class_tier_6": 1125,
      "class_tier_7": 1250,
      "class_tier_8": 1375,
      "class_tier_9": 1500
    },
    "avatar": {
      "avatar_unknown": "❔",
      "avatar_tier_new": "🌱",
      "avatar_tier_1": "🕳️",
      "avatar_tier_2": "🥚",
      "avatar_tier_3": "🐣",
      "avatar_tier_4": "🐥",
      "avatar_tier_5": "🥉",
      "avatar_tier_6": "🥈",
      "avatar_tier_7": "🥇",
      "avatar_tier_8": "🏆",
      "avatar_tier_9": "👑"
    }
  }
}
```