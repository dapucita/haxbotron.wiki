# Haxbotron
Welcome to the `Haxbotron Wiki`!

This wiki shows you detailed informations about `Haxbotron` Project.

Check also `README.md` and documents in `docs`.

## Quick Start
You can start `Haxbotron` with [this document](https://github.com/dapucita/haxbotron/wiki/Getting-Started).

## Operating Structure
![haxbotron-img](https://user-images.githubusercontent.com/45658904/107004380-89a43d00-67d1-11eb-919b-90250adbc4a6.png)

`Game Server`(Core), `DB Server`, and `API Server` launch independently and then work together.

`3rd party Applications(and Services)` can access game data via `API Server`.

After connected to `Web-based Management System`, new game host can be created.

`Game Server` will open `Puppeteer`, a headless chromium browser, and inject the bot script written in `JavaScript`, that is compiled from `TypeScript` and bundled by `Webpack`, to `Haxball Headless Host`.

So players can play in the game room powered by `Haxbotron` headless host.

## Other Links
[Haxball Headless Host Tutorial](https://github.com/dapucita/haxbotron/wiki/%5BKorean%5D-HaxBall-Headless-Host) for Korean

[HaxBall Headless Host API](https://github.com/haxball/haxball-issues/wiki/Headless-Host)🗗

[haxball-hotsmall-challenge](https://github.com/dapucita/haxball-hotsmall-challenge)🗗

## Copyrights 
![MIT Licence](https://img.shields.io/github/license/dapucita/haxbotron?style=flat-square)