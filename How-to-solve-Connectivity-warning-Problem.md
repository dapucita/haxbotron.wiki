# How to solve Connectivity warning Problem

If you are hosting on a VPS using Chrome version 78 or greater,

it is required to disable the Local IP WebRTC Anonymization feature for the host to work.

Run chrome with the command flag `--disable-features=WebRtcHideLocalIpsWithMdns` to disable the feature.

## How to solve this problem

first, open your texteditor and edit `index.ts`

and find this part:

```
const browser = await puppeteer.launch({
        headless: isOpenHeadless,
        args: ['--no-sandbox', '--disable-setuid-sandbox']
    });
```

you have to edit `args` part, like this:

```
const browser = await puppeteer.launch({
        headless: isOpenHeadless,
        args: ['--no-sandbox', '--disable-setuid-sandbox', '-disable-features=WebRtcHideLocalIpsWithMdns']
    });
```

then you can run the bot without connection problems.
