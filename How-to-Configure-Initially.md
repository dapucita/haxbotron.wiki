# How to Configure Initially

You can configure some initial settings for Haxbotron application.

You don't have to build(compile) again after configure, so it is very convenient.

*Tweaks settings in previous versions are also intergrated into this way.*

## How to set
First create `.env` file into the directory where `game server(core) is located.

After create the file, open and edit by text editor and save it.

You don't have to build(compile) again after configure, but you need to restart your bot application for reflect some changes.

*Refer to `.env.sample` file if you feels difficult to set up.*

### Cautions
Do not share `.env` file with other people.

Especially it is recommended to be careful not to leak it out if important information is contained. 

If the bot makes some errors after configure `.env` file, you'd better to check again the correct format.

## Tweaks for slove problems
You can set some tweaks options to fix various problems with the bot.

### Local IP WebRTC Anonymization
If you are suffering connection problem with vps server, disable this option. Set as `false` for disable this option.

```Shell
TWEAKS_WEBRTCANOYM = false
```

### Overriding GeoLocation
If your game room was displayed with wrong location, enable this option and set as your correct location.

Set as `true` for enable this option, and change `CODE`(country), `LAT`(latitude), `LON`(longitude) as your location.

```Shell
TWEAKS_GEOLOCATIONOVERRIDE = true
TWEAKS_GEOLOCATIONOVERRIDE_CODE = "KR"
TWEAKS_GEOLOCATIONOVERRIDE_LAT = 37.5665
TWEAKS_GEOLOCATIONOVERRIDE_LON = 126.978
```
