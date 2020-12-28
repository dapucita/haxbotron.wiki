# How to disable some game commands

You can disable certain commands by edit `resources/command.json`.

Open `resources/command.json` and find `_disabledCommandList` part.

```
"_disabledCommandList": [
    "sampledisabledcommandname1"
    ,"sampledisabledcommandname2"
],
```

If you want to add disabled list, type the command name with double quote mark and insert comma.

For example, you can disable `!afk`, `!stats` and `!statsreset` commands like this:
```
"_disabledCommandList": [
    "afk"
    ,"stats"
    ,"statsreset"
],
```

You have to save this file and build again if you changed disabled list.
```
npm run build
```