**Sorry, these documents are being revised now.**

**For more information, please visit our [Discord](https://discord.gg/qfg45B2).**

***

# Haxbotron
Welcome to the `Haxbotron Wiki`!

This wiki shows you detailed informations about `Haxbotron` Project.

Check also `README.md` and documents in `docs`.

## Operating Structure
![structure](https://user-images.githubusercontent.com/45658904/103480865-5fe6a780-4e1a-11eb-8831-c386df8e2329.png)

`Game Server(core)`, `DB Server`, and `API Server` launch independently and then work together.

`3rd party Applications(and Services)` can access game data via `API Server`.

After connected to `Game Server` by `Server Manager`, new game host will be created with initial configuration data.

`Game Server` will open `Puppeteer`, a headless chromium browser, and inject the bot script written in Javascript, that is compiled from Typescript and bundled by Webpack, to `Haxball Headless Host`.

So players can play in the game room powered by headless host.

## Other Links
[Haxball Headless Host Tutorial](https://github.com/dapucita/haxbotron/wiki/%5BKorean%5D-HaxBall-Headless-Host) for Korean

[HaxBall Headless Host API](https://github.com/haxball/haxball-issues/wiki/Headless-Host)🗗

[haxball-hotsmall-challenge](https://github.com/dapucita/haxball-hotsmall-challenge)🗗

## Copyrights 
![MIT Licence](https://img.shields.io/github/license/dapucita/haxbotron?style=flat-square)