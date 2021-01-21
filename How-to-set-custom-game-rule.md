# How to set custom game rule
Built-in game rules are provided, but you can use your own game rule.

You can check some built-in rules in `core\model\GameRules\preset` directory.

In this document, suppose that you will load built-in maps named as `gbhothuge` and `gbtraining`.

_See also [How to load custom map](https://github.com/dapucita/haxbotron/wiki/How-to-load-custom-map)._

## Step 1. Set the game rule
Create your custom file(`*.rule.ts`) and edit:

```js
import { GameRule } from "../GameRule";
import * as gbhothuge from "../../../resources/stadium/gbhothuge.hbs";
import * as gbtraining from "../../../resources/stadium/gbtraining.hbs";

export var gameRule: GameRule = {
    ruleName: "[rule name]",
    ruleVersion: "[rule version]",
    ruleAuthor: "[rule author]",
    ruleDescripttion: "[rule description]",
    requisite: {
        minimumPlayers: [player minimum requisite],
        eachTeamPlayers: [team quota] ,
        timeLimit: [time limitation of the game match],
        scoreLimit: [score limitation of the game match],
        teamLock: [allow players move team]
    },
    autoAdmin: [automatic grant admin permission],
    autoOperating: [automatic game operating],
    captain: [captain mode],
    statsRecord: [stats recording],
    defaultMap: gbhothuge.stadiumText,
    readyMap: gbtraining.stadiumText
}
```

You have to set some options in the `gameRule` block.

Edit `ruleName`, `ruleVersion`, `ruleAuthor`, `ruleDescripttion` properties for explain your game rule.

The game room will be operated as training(ready) mode until `minimumPlayers` is met.

After sufficient players are joined, each team will be have players as `eachTeamPlayers`.

The game match will be end when `timeLimit` and `scoreLimit` are reached.

If you set `teamLock` as `true`, the players couldn't move their team without admin.

The bot will appoint admin player automatically when `autoAdmin` is enabled.

And the game room and match will be operated automatically when `autoOperating` is enabled.

Enable `statsRecord` if you want to use ranking system and record players' stats.

Set your map file as `defaultMap` and `readyMap`. See also [How to load custom map](https://github.com/dapucita/haxbotron/wiki/How-to-load-custom-map).

_`captain` is not supported yet._

## Step 2. Load the game rule
Open `bot.ts` and edit:

```js
...
import { gameRule } from "./model/GameRules/preset/captain.rule";
...
```

`captain.rule` is name of the game rule file.

After that, build again for apply the changes.

> npm run build