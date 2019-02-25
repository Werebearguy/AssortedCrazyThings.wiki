## Config (NOT YET IMPLEMENTED)
The config is located at `Documents\My Games\Terraria\ModLoader\Mod Configs\AssortedCrazyThings.json`
and offers the following customization options:

* Enable/Disable Cute Slimes spawning:
    * `"CuteSlimes": x`, set x to either `true` or `false`, default to `true`
* Enable/Disable Walking Tombstones spawning:
    * `"WalkingTombstones": x`, set x to either `true` or `false`, default to `true`
* Enable/Disable everything besides pets:
    * `"PetsOnly": x`, set x to either `true` or `false`, default to `false`
    * Setting it to `true` will unload everything not related to pets. Most NPCs that drop pet summons will still spawn. For exceptions, read the [Items: Pets](https://github.com/Werebearguy/AssortedCrazyThings/wiki/Items:-Pets) Page.

* **WARNING**: Watch the syntax! Setting x to something not specified (i.e `yes` or `True` instead of `true`) will cause the config to be reset to the default.

The `"version"` setting is there to track the config version and its contents, so in case an update makes a new customization option available, it will be updated automatically, and the whole config will be reset to the default.