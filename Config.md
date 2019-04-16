## Config
The config is located at `Documents\My Games\Terraria\ModLoader\Mod Configs\AssortedCrazyThings.json`
and offers the following customization options:

* `CuteSlimesPotionOnly`:
    * Affects the way [Cute Slimes](https://github.com/Werebearguy/AssortedCrazyThings/wiki/NPCs:-Common-Entities#cute-slimes) spawn and how the [Jellied Ale](https://github.com/Werebearguy/AssortedCrazyThings/wiki/Items:-Consumables#jellied-ale) works
    * `true` or `false`, default to `true`
    * `true`: Cute Slimes won't naturally spawn. Consuming Jellied Ale makes them spawn for the duration of the buff
    * `false`: Cute Slimes will spawn naturally. Consuming Jellied Ale makes them spawn more often for the duration of the buff
* `WalkingTombstones`:
    * Enable/Disable Walking Tombstones spawning
    * `true` or `false`, default to `true`

* **WARNING**: Watch the syntax! Setting something not specified (i.e `yes` or `True` instead of `true`) will cause the config to be reset to the default.

The `"version"` setting is there to track the config version and its contents, so in case an update makes a new customization option available, it will be updated automatically, and the whole config will be reset to the default.