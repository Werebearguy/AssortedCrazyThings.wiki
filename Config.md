## Config
This mod features an ingame config accessed by pressing the cog icon near the "?" for the mod description in the Mods menu, or ingame in Mod Configurations. It offers two configs, the first being the `Client Config`, and the second one being `Content Config (Server)`. You can switch between them by pressing the '<' and '>' buttons at the bottom.

### Client Config
This config contains individual adjustments which won't affect the other player's experience if played on a server.

* [Goblin Underlings](./Items;-Weapons#goblin-underlings) - Minion Options:
    * `Auto-summon`: Enable to auto-summon this minion upon spawning if the item is in your inventory. Defaults to `On`
    * `Armor progression`: Enable to show armor progression. Defaults to `On`
    * `Rocket Boots`: Enable to show rocket boots (with progression) while flying. Defaults to `On`
    * `Dialogue frequency`: Control how often this minion will display dialogue (in percent). 0 for off. Defaults to `100%`

### Content Config (Server)
This config contains broad adjustments which will affect the other player's experience if played on a server (but it still applies to singleplayer!).
Changing this config requires you to be in the main menu, and then reloading mods for the changes to take effect.
Most of this config contains toggles that let you control content added by this mod.

* `Bosses`: Toggles all boss content. This affects everything associated with bosses, such as loot and any items crafted from that loot. Defaults to `On`
    * Takes precedence over more specific configs
* `Cute Slimes`: Toggles all [Cute Slime](./NPCs;-Common-Entities#cute-slimes) content, such as the [pets](./Items;-Pets#cute-slimes) and their [vanity](./Items;-Pet-Vanity#cute-slime-vanity). Defaults to `Off`
    * Takes precedence over more specific configs
* `Hostile`: Harmful entities - This includes pets obtained by catching. Defaults to `On`
* `Friendly`: Harmless entities - This includes pets obtained by catching. Defaults to `On`
* `Dropped Pets`: Pets that drop from hostile entities. Defaults to `On`
* `Other Pets`: Pets that are crafted, sold, or otherwise obtained - This does not include NPCs caught as pets. Defaults to `On`
* `Weapons`: Items that deal damage - Includes ammunition. Defaults to `On`
* `Tools`: Tools and useful items. Defaults to `On`
* `Placeables (functional)`: Placeable functional tiles and objects. Defaults to `On`
* `Placeables (decorative)`: Placeable decorative tiles and objects. Defaults to `On`
* `Armor`: Armor with stats. Defaults to `On`
* `Vanity`: Vanity armor. Defaults to `On`
* `Accessories`: Accesssories with effects. Defaults to `On`
* `Vanity Accessories`: Accessories without effects. Defaults to `On`
* `Boss Consolation`: [Accessories](./Items;-Accessories#consolation) that drop for failing to defeat a vanilla boss within 5 attempts. Defaults to `On`
* `'The Amulet of Many Minions' cross-mod content`: Content that is available when the ["The Amulet of Many Minions"](https://steamcommunity.com/sharedfiles/filedetails/?id=2565770836) mod is enabled, such as combat pets
* `Cute Slimes Potion Only`: Affects the way [Cute Slimes](./NPCs;-Common-Entities#cute-slimes) spawn and how the [Jellied Ale](./Items;-Consumables#jellied-ale) works. Defaults to `On`
    * Only works if `Cute Slimes` are enabled beforehand
    * `On`: Cute Slimes won't naturally spawn. Consuming Jellied Ale makes them spawn for the duration of the buff
    * `Off`: Cute Slimes will spawn naturally. Consuming Jellied Ale makes them spawn more often for the duration of the buff
