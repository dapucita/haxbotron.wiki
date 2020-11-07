# Haxbotron
Welcome to the haxbotron wiki!

This wiki shows you detailed informations about Haxbotron application.

Most fundamental informations are on README.md :)

# Operating principle
![](https://user-images.githubusercontent.com/45658904/60391343-5bf01000-9b27-11e9-969b-c1a9782f52ff.png)

The bot launcher loads puppeteer -headless web browser- in first time.

After that, an webpack-bundled javascript file that compiled from typescript will be injected that headless host.

At the same time, the launcher starts RESTful api server that combined with database server for CRUDs player's data.

This structures are not implemented yet :D

# Commands Usages
Any players can command via chat on the game. Available commands are depends on player's hierarchy level.

# Other Links
[HaxBall Headless Host API](https://github.com/haxball/haxball-issues/wiki/Headless-Host)

# Copyrights 
![MIT Licence](https://img.shields.io/github/license/dapucita/haxbotron?style=flat-square)