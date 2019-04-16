## Config
The config is located at `Documents\My Games\Terraria\ModLoader\Mod Configs\AssortedCrazyThings.json`
and offers the following customization options:

* Enable/Disable Cute Slimes spawning:
    * `"CuteSlimesPotionOnly": x`, set x to either `true` or `false`, default to `true`
    * Affects the way [Cute Slimes](https://github.com/Werebearguy/AssortedCrazyThings/wiki/NPCs:-Common-Entities#cute-slimes) spawn and how the [Jellied Ale](https://github.com/Werebearguy/AssortedCrazyThings/wiki/Items:-Consumables#jellied-ale) works
* Enable/Disable Walking Tombstones spawning:
    * `"WalkingTombstones": x`, set x to either `true` or `false`, default to `true`

* **WARNING**: Watch the syntax! Setting x to something not specified (i.e `yes` or `True` instead of `true`) will cause the config to be reset to the default.

The `"version"` setting is there to track the config version and its contents, so in case an update makes a new customization option available, it will be updated automatically, and the whole config will be reset to the default.