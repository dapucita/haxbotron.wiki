_This document is outdated. Please visit our Discord._


# How to load custom map
You can use built-in maps and other custom maps.

In this document, suppose that you will load built-in maps named as `gbhothuge` and `gbtraining`.

Open your game rule file(`*.rule.ts`) and edit:

```js
...
import * as gbhothuge from "../../../resources/stadium/gbhothuge.hbs";
import * as gbtraining from "../../../resources/stadium/gbtraining.hbs";
...
export var gameRule: GameRule = {
    ...,
    defaultMap: gbhothuge.stadiumText,
    readyMap: gbtraining.stadiumText
}
```

Load map files with `import` and then, set `defaultMap` and `readyMap`.

You have to build again for apply changes.

> npm run build

## Use external maps
You can also use external maps, not built-in.

First, you have to create `*.hbs.ts` file in `resources\stadium` directory.

Open your new stadium map file and edit:

```js
export var stadiumText: string = `
    [paste here .hbs haxball map file]
`
```

After that, set the game rule file and build again.