# How to fix wrong location problem

If your room has wrong location, you can have to `bot.ts`.

## How to solve this problem

first, open your texteditor and edit `bot.ts`

and find this part:

```
// TWEAKS : If your bot has wrong location, use this patch
/*
,geo: {
    code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}
*/
```

you have to remove comment symbol, like this:

```
// TWEAKS : If your bot has wrong location, use this patch

,geo: {
    code: "KR"
    ,lat: 37.5665
    ,lon: 126.978
}

```

then you can run the bot without geo location problems.

If you want set to other location, change `code` `lat` `lon` part.
