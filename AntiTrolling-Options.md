# AntiTrolling Options
You can decide whether to use these features by modifying the `resources/settings.json` file.

If the file has been modified, you have to command `npm run build` in command-line once again to reflect it completely.

_Notice that 1000 milliseconds are equivalent to 1 second._

## Away From Keyboard
`afkCountLimit` : Limitation for allow Away from keyboard

## Chat Profanity Filter
`chatFiltering` : Switch on/off for filtering chat messages

## Anti Rejoin Flood
`antiJoinFlood` : Switch on/off for Anti rejoin flooding

`joinFloodAllowLimitation` : Limitation for allow rejoin in a row

`joinFloodIntervalMillisecs` : Time interval limitation for allow rejoin

`joinFloodBanMillisecs` : Prohibited time for join again

## Anti Chat Flood
`antiChatFlood` : Switch on/off for Anti chat flooding (eg. chat rush)

`chatFloodCriterion` : Limitation for allow chat in a row

## Anti OGs Flood
`antiOgFlood` : Switch on/off for Anti OGs flooding

`ogFloodCriterion` : Limitation for make OGs in a row

`ogFloodBanMillisecs` : Prohibited time for join again

## Prohibit Ban Without Permission
`antiBanNoPermission` : Switch on/off for Prohibit Ban Without Permission

`banNoPermissionBanMillisecs` : Prohibited time for join again

## Prohibit Game Starting With Insufficient Players
`antiInsufficientStartAbusing` : Switch on/off for Game Starting With Insufficient Players

`insufficientStartAllowLimitation` : Limitation for game starting abusing in a row

`insufficientStartAbusingBanMillisecs` : Prohibited time for join again

## Prohibit Player Kick Abusing
`antiPlayerKickAbusing` : Switch on/off for Prohibit Player Kick Abusing

`playerKickAllowLimitation` : Limitation for kick abusing in a row

`playerKickIntervalMillisecs` : Time interval limitation for allow kick in a row

`playerKickAbusingBanMillisecs` : Prohibited time for join again

## Prohibit AFK Notifications Of Muted Players
`antiAFKFlood` : Switch on/off for Prohibit AFK Notifications Of Muted Players

## Prohibit Mute Abusing
`antiMuteAbusing` : Switch on/off for Prohibit Mute Abusing

`muteAllowIntervalMillisecs` : Time interval limitation for allow mute such player again

`muteDefaultMillisecs` : Default mute time by system (eg. chat flood)