You can find the changelogs on [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/changelog/2795859323) too.

------------
May 16th, 2024 (1.4.6.3)
------------
**==Latest stable version==**

**==Latest preview version==**

Small update to address feedback from players

* FIXES:
    * Fixed some effects not applying properly on sentry damage
    * Fixed Infinity Rocket not working with Celebration MK2 and other fancy rocket launchers
    * Fixed Young Harpy being damageable even with Guide to Critter Companionship active
    * Fixed Animated (Spell) Tome enemies not facing in the direction they are moving

* CHANGES:
    * Changed Animated Tome, Chunky, Meatball, Horned Slime, Ocean Slime, Sting Slime, and Turtle Slime to be actual critters with 5 health and 0 damage
    * Changed Breath of Spazmatism to match 1.4.4 Flamethrower visuals and functionality. This results in a ~100% buff overall

------------
Mar 9th, 2024 (1.4.6.2)
------------

Minor update to flesh out some things

* FIXES:
    * Fixed Possessed Goldfish name swap on "Crimson" and "Corruption" alternate costumes
    * Fixed Possessed Goldfish facing the wrong way when swimming

* ADDITIONS:
    * Pets
        * Woby now has an AoMM version with a different appearance
    * Pet Vanity
        * Added new appearances to several pets, found when using the Costume Suitcase:
            * Ocean Slime (dedicated to GodHybrid)

* CHANGES:
    * Sigil of the Talon now prevents the grappling hook from latching onto a tile if atleast one enemy was hit
    * Goblin Underling items can now be transmuted into one another via Shimmer
        * Satchel of Goodies -> Well-Loved Doll -> Dented Coin -> repeat
    * Goblin Underlings now have visible rocket boots displayed based on the progression tier. This can be disabled in the configuration
    * Enchanted Sword (vanity pet) is now a light pet and emits light
        * Updated its glow to be more visually pleasing
        * As a consequence, it loses its AoMM version
    * Modified the sprites for the following Minions:
        * Drone Controller drones

------------
Dec 10th, 2023 (1.4.6.1)
------------

Hotfix.

* FIXES:
    * Fixed Wyvern Campfire and Star Rod not dropping when turned off

------------
Dec 1st, 2023 (1.4.6)
------------

Russian localization.

* FIXES:
    * Fixed Goblin Underling Ranged classes' Jester's Arrows flying past the target
    * Fixed Sigil of the Wing displaying the wrong cooldown duration
    * Fixed some typos
* ADDITIONS:
    * General
        * Added Russian localization (thanks GodHybrid!)

------------
Nov 23rd, 2023 (1.4.5)
------------

Goblin Underling overhaul.

* FIXES:
    * Fixed Everglow Lantern not having right click targeting functionality
* CHANGES:
    * Satchel of Goodies:
        * Now a minion that uses minion slots
        * Rebalanced to account for using a minion slot
        * Now attacks while airborne
        * Two new tiers (post-Wall of Flesh, post-Cultist)
        * Right Click functionality changed to cycle through classes (Melee -> Magic -> Ranged), each with their own attacks and armor
        * Reworked and expanded chatter
    * Buffed Everglow Lantern and Everhallowed Lantern:
        * Minions now don't lose track of the attacked enemy after dashing through tiles
        * Everglow Lantern: Minions now use local i-frames (it was static before)
        * Everhallowed Lantern: Soul of Fright now inflicts Acid Venom instead of Poison
* ADDITIONS:
    * General
        * Added Simplified Chinese localization (thanks GamMa!)
    * Weapons
        * [Dented Coin](./Items;-Weapons#dented-coin) and [Well-Loved Doll](./Items;-Weapons#well-loved-doll)
            * Minion summoning weapons that function similarly to the Satchel of Goodies. These minions can be used alongside the Satchel of Goodies

------------
Sep 20th, 2023 (1.4.4.5)
------------

Preview Maintenance.

* FIXES
    * Fixed silent error in logs when certain pets are summoned in multiplayer
    * Fixed some entities not having the correct name on mouseover, lifeform analyzer, and bestiary
* CHANGES
    * Golden Extendo-Net now catches underworld critters
    * Guide Voodoorang now affected by Bangarang mod
    * Sigil of the Wing now displays a blue outline on the health bar while invincible
    * All Demon Eye and Wandering Eye variants now count towards the vanilla (basic) Demon Eye and Wandering Eye kill counts in the bestiary
* ADDITIONS
    * Added [Soul Harvester Relic (Colored)](./Items;-Placeable#soul-harvester-relic)

------------
August 6th, 2023 (1.4.4.4)
------------
**==Latest stable version==**

Maintenance.
* FIXES
    * Fixed Cute Slimes not spawning on the "don't dig up" seed
    * Fixed Horned Slime spawning on the starting island on the "don't dig up" seed
    * Fixed Godly Torch not dropping
    * Fixed Soul Harvester not spawning gore on death
    * Fixed glitches with various visual effects when the "Blood and Gore" setting is disabled
    * Fixed incompatibility with Stars Above
* CHANGES
    * Nerfed Stone Soldier sword and contact damage
    * [AoMM] Nerfed Bottle of Restless Eyes pet firerate
* ADDITIONS
    * Added Magic Storage Shadow Diamond to Soul Harvester loot on first defeat

------------
June 24th, 2023 (1.4.4.3)
------------

Preview maintenance.
* FIXES
    * Now possible to achieve 100% Bestiary completion (several entities were bugged)
    * Fixed several hostile entities which can be caught sometimes taking damage on spawn
    * Fixed Lil Wraps not having a walking animation

------------
June 10th, 2023 (1.4.4.2)
------------

Preview maintenance.
* FIXES
    * Fixed Boss Checklist compatibility with newest version
    * Fixed various enemies and critters not tinting their color from Hunter Potion and some debuffs

------------
June 9th, 2023 (1.4.4.1)
------------

Preview maintenance.
* FIXES
    * Fixed Mod not working on preview
    * Fixed Slime Handler Knapsack default slimes not appearing
    * Fixed Boss Checklist compatibility not working

------------
June 4th, 2023 (1.4.4)
------------

Small size update porting the mod to 1.4.4, adding some new pets, and making the mod localizable

* FIXES
    * Fixed Wyvern Campfire effect having shorter range than intended
    * Fixed Guide Voodoorang potentially summoning more than one Wall of Flesh if submerged in lava and more than one Guide is present
    * Fixed missing "Daytime" and "Graveyard" bestiary tags on some entities
    * Fixed Stone Soldier sword attack range being inconsistent
    * Fixed Cute Dungeon and Cute Lava Slime dropping gel
    * Fixed Dessicated Leather drop from Treasure Bag (Soul Harvester) being 1x50% instead of 2x100%
* CHANGES
    * All stackable items now have a maximum stack of 9999
    * Sigil of the Beak, Sigil of the Wing, and Sigil of the Talon can now be transformed into eachother via Shimmer
    * Certain enemies and critters now transform into Shimmer Slime or Faeling via Shimmer
    * Changed Crazy Bundle of Assorted Balloons recipe
    * Resprited Mini Megalodon and Goblet pets
* ADDITIONS
    * General
        * All pets now appear on the player select screen
        * Mod is now localizable. Read the mod description for more info
    * Accessories
        * [Silly Balloon Kit](./Items;-Accessories#silly-balloon-kit)
    * Pets
        * [Cute Slimes](./Items;-Pets#cute-slimes)
            * Cute Corrupt Jungle Slime
            * Cute Crimson Jungle Slime
            * Cute Pink Ice Slime
            * Cute Purple Ice Slime
            * Cute Red Ice Slime
            * Cute Golden Slime
            * Cute Honey Slime
            * Cute Shimmer Slime
* REMOVALS
    * Accessories
        * Removed Cobballoon and Eye-lloons, replaced by Silly Balloon Kit

------------
Apr 9, 2023 (1.4.3)
------------

**==Latest stable version==**

Medium size update changing the first encounter with the Soul Harvester as well as a revamp to its loot, including new Soul Harvester themed weaponry
* FIXES
    * Fixed Freed Dungeon Soul Journey Mode research count being 1 instead of 15
    * Fixed Magic Slime Sling slimes moving towards the player instead of an enemy right when they appear
    * Fixed Plague of Toads cloud not appearing for newly joined players in multiplayer
    * Fixed wording in Horned Slime bestiary entry
    * Fixed some critters getting hurt by certain projectiles when they shouldn't
* CHANGES
    * Reworked first encounter with the [Soul Harvester](./NPCs;-Boss-Entities#soul-harvester), now doesn't appear as soon as you enter the dungeon anymore
        * Changed Freed Dungeon Soul drop amount from 15 to 25, does not increase with player count, and no longer requires using a Bug Net to collect
        * Changed Dessicated Leather drop amount from 1 to 2
        * Changed soul absorb count from 15 to 36, thus taking longer to transform
    * Buffed Everburning Candle to inflict Hel-fire, and Everfrozen Candle to inflict Frostbite. Same buffs apply to Everburning Candelabra
    * Buffed Plague of Toads cloud duration from 1 to 5 minutes
    * Changed Everglow Lantern recipe and sprite to match new weapons
    * Reworked Sigil of Emergency to [Sigil of the Beak](./Items;-Accessories#sigil-of-the-beak)
    * Reworked Sigil of Pain Suppression to [Sigil of the Wing](./Items;-Accessories#sigil-of-the-wing)
    * Reworked Sigil of Retreat to [Sigil of the Talon](./Items;-Accessories#sigil-of-the-talon)
    * Reworked Sigil of Last Stand to [Sigil of the Harvester](./Items;-Accessories#sigil-of-the-harvester), now includes all 3 sigils' effects
* ADDITIONS
    * General
        * Soul Harvester first stage debuff now shows the total soul absorb count in its tooltip
    * World Generation
        * [Soul Harvester Room](./World-Generation#soul-harvester-room)
    * Weapons
        * [Bone-Cleaving Fang](./Items;-Weapons#bone-cleaving-fang)
        * [Bone-Shatter Longbow](./Items;-Weapons#bone-shatter-longbow)
        * [Talonstorm](./Items;-Weapons#talonstorm)
    * Placeables
        * [Antique Chest](./Items;-Placeable#antique-chest)
        * [Antique Cage](./Items;-Placeable#antique-cage)
    * Consumable
        * [Antique Key](./Items;-Placeable#antique-cage)

------------
Oct 30, 2022 (1.4.2)
------------

Small update containing some halloween themed pet vanity.

* FIXES
    * Fixed transparency on Baby Ichor Sticker pet
* ADDITIONS
    * Pet Vanity
        * Added new appearances to several pets, found when using the Costume Suitcase
            * Joyous Slime
            * Docile Demon Eye
            * Posessed Goldfish

------------
Oct 14, 2022 (1.4.1)
------------

Medium size update containing cross-mod content with the ["The Amulet of Many Minions"](https://steamcommunity.com/sharedfiles/filedetails/?id=2565770836) mod.

* FIXES
    * Fixed some content being mislabeled in the config causing certain features to not work under some configurations
    * Fixed Breath of Spazmatism and True Legendary Wooden Sword projectiles not counting as their intended class
    * Fixed Cute Pink Slime pet not being its proper size and floating above the ground
    * Fixed Possessed Goldfish running away after the player was submerged in water once
    * Fixed Tiny Ominous Coin (which summons Dwarf Cultist) not being equipable in the light pet slot
    * Fixed Swarm of Cthulhu and Fairy Swarm getting stuck inside the player after a while
* ADDITIONS
    * General
        * Added cross-mod content with the ["The Amulet of Many Minions"](./Cross-Mod-Content#the-amulet-of-many-minions) mod
            * 62 pets (all existing pets except Cute Slimes and light pets) received a ["combat pet"](https://terrariamods.fandom.com/wiki/AmuletOfManyMinions/CombatPets) item
            * Only available if that mod is enabled (and up-to-date)
            * Toggleable in the config
    * Accessories
        * Added Deerclops [consolation prize](./Items;-Accessories#consolation)
    * Pets
        * Several vanilla enemies can now drop new pets
            * Deerclops drops [Dog Lover's Badge](./Items;-Pets#woby)
    * Pet Vanity
        * New [Cute Slime vanity items](./Items;-Pet-Vanity#available-items) have been added
            * Cute Pumpkin Mask 

------------
July 21, 2022 (1.4.0.14)
------------

* FIXES:
    * Fixed mod not loading on 1.4-preview
    * Fixed True Legendary Wooden Sword projectile not scaling with damage modifiers of any kind

------------
June 30, 2022 (1.4.0.13)
------------

* FIXES:
    * Fixed some pets being visually offset

------------
June 21, 2022 (1.4.0.12)
------------

* Add workshop icon

* FIXES:
    * Fixed Animated Spell Tome and Gold Giant Grasshopper causing an error on servers

------------
June 1, 2022 (1.4.0.11)
------------

* preview maintenance

------------
May 23, 2022 (1.4.0.10)
------------

Small update with some tweaks between 1.4.0.4 and 1.4.0.10 (preview maintenance)

* FIXES:
    * Fixed Sigil of Emergency not dealing damage
    * Fixed some incompatibilities with other mods such as Summoner's Shine
* CHANGES:
    * Added hostile slimes towards the list of slimes that are affected by Royal Gel.
    * Buffed Sight of Retinazer by halving immunity time (now every shot hits an enemy)

------------
May 2, 2022 (1.4.0.4)
------------

Small update with some tweaks.

* FIXES:
    * Fixed some Drone Controller minion targeting issues on small enemies
* CHANGES:
    * Changed Fairy Slime, Joyous Slime, and Cute Slimes to count as critters in the bestiary
    * Changed Cloudfish, Bass, and Bloated Bait Thief to get affected by Guide To Critter Companionship
    * Nerfed Ornery Shrimp catch rate and sell price
    * Nerfed spawn rate of Stone Soldier in hardmode
    * Updated sprites for:
        * Plantera Sprout pet

------------
Apr 21, 2022 (1.4.0.3)
------------
Small update to address changes on the 1.4-preview beta of tModLoader.

* FIXES:
    * Fixed bugs caused by changes on the 1.4-preview beta of tModLoader
    * Fixed bug that prevented Torch God's Favor from being dropped in multiplayer
    * Fixed Joyous Slime being targetable by minions
    * Fixed visual glitch with various slime pets/minions
* CHANGES:
    * Changed Joyous Slime, Fairy Slime, and Cute Slimes to get affected by Guide To Critter Companionship

------------
Apr 18, 2022 (1.4.0.1)
------------
The mod is now available on the 1.4-stable beta of tModLoader!

* FIXES:
    * Fixed some missing tooltips
    * Fixed glitch when looking up Soul Harvester in the bestiary
* CHANGES:
    * Magic Slime Sling slimes now fit through 1x1 gaps
    * Companion Soul now doesn't swap sides if both variants are summoned

------------
Apr 17, 2022 (1.4)
------------
Port to tModLoader 1.4 and Journey's End content

* FIXES
    * Fixed some pets not being dyeable
    * Fixed some visual offsets on various UIs
    * Fixed Drone Controller: Shield Drone shield getting reduced twice in 1 hit
    * Fixed Wandering Eye variants not dropping loot
* CHANGES
    * Updated to work on tModLoader 1.4, alongside latest Journey's End content
    * Reworked the Soul Harvester encounter
    * Changed Fairy Slime and previously hostile Cute Slimes to be friendly
    * Changed Young Harpy, Cute Gastropod, Joyous Slime, Fairy Slime, and Cute Slimes to not get hurt by enemies
    * Changed recipes of Juicy Vertebrae and Sleeping Ichor Sticker
    * Changed recipes of Everburning Candle, Everburning Cursed Candle, Everburning Shadowflame Candle, and Everfrozen Candle
    * Changed recipe of Star Forge
    * Changed Idol of Decay to unconsumable, and obtainment method
    * Changed Bottled Cute Princess Slime to drop from King Slime
    * Changed Companion Soul to have a face and change its expression depending on the circumstances
    * Changed Plague of Toads cloud to stack with Crimson Rod cloud
    * Changed rarities for all items
    * Changed sell prices for some items
    * Changed Walking Tombstones to spawn in the Graveyard biome
    * Changed Legendary Wooden Sword into a shortsword and changed it's obtainment method
    * Buffed projectile damage of True Legendary Wooden Sword
    * Buffed Breath of Spazmatism damage
    * Modified the sprites for the following Items:
        * Animated Tome
        * Breath of Spazmatism
        * Chunky's Eye
        * Companion Soul
        * Desiccated Leather
        * Docile Demon Eye
        * Empowerment Flask
        * Enhanced Hunter Potion
        * Everburning Candelabra
        * Everburning Candle
        * Everburning Cursed Candle
        * Everburning Shadowflame Candle
        * Everfrozen Candle
        * Everglow Lantern
        * Everhallowed Lantern
        * Freed Dungeon Soul
        * Harvester Wings
        * Harvester Armor Set
        * Idol of Decay
        * Legendary Wooden Sword
        * Loose Dungeon Soul
        * Meatball's Eye
        * Sight of Retinazer
        * Sigil of Emergency
        * Sigil of Pain Suppression
        * Sigil of Retreat
        * Sigil of Last Stand
        * Soul Harvester Mask
        * Tiny Twins
        * True Legendary Wooden Sword
    * Modified the sprites for the following Pets:
        * Animated Tome
        * Baby Antlion
        * Baby Ocram
        * Chunky and Meatball
        * Companion Soul
        * Cute Gastropod
        * Cute Slime
        * Docile Demon Eye
        * Lil Wraps
        * Mini Fishron
        * Personal Moon
        * Personal Sun
        * Tiny Twins
        * True Observing Eye
        * Wall Fragments
        * Wyverntail
        * Young Harpy
        * All slimes
    * Modified the sprites for the following Tiles:
        * Cute Slime Statue
    * Modified the sprites for the following NPCs:
        * Animated Spell Tome
        * Animated Tome
        * Bass
        * Bloated Bait Thief
        * Cute Gastropod
        * Cute Slime
        * Meatball's Eye
        * Megalodon
        * Young Harpy
        * All slimes
    * Modified the sprites for most pet buffs
* ADDITIONS
    * General
        * New [config](./Config) that lets you control content added by this mod
        * Support for the bestiary
        * Support for Journey Mode research
    * Accessories
        * Added [consolation prizes](./Items;-Accessories#consolation) for
            * Queen Slime
            * Empress of Light
        * Added [Crazy Bundle of Assorted Balloons](./Items;-Accessories#crazy-bundle-of-assorted-balloons)
    * Consumables
        * [Soul Harvester Treasure Bag](./Items;-Consumables#treasure-bag-soul-harvester)
    * Pet Vanity
        * Added new appearances to several pets, found when using the Costume Suitcase
            * Baby Antlion
            * Personal Moon
            * Young Harpy
            * Bottled Sting Slime (previously separate items)
            * Wall Fragments
        * New [Cute Slime vanity items](./Items;-Pet-Vanity#available-items) have been added
            * Cute Bunny Suit
    * Placeables
        * 4 [Paintings](./Items;-Placeable#paintings): "Fields of Joy", "A Study of Slate", "The Portrait", and "SCP-3515"
        * [Soul Harvester Relic](./Items;-Placeable#soul-harvester-relic)
        * [Soul Harvester Trophy](./Items;-Placeable#soul-harvester-trophy)
        * [Star Rod](./Items;-Placeable#star-rod)
    * Pets 
        * Several modded enemies can now drop new pets
            * Soul Harvester drops [Stubborn Bird Soul](./Items;-Pets#stubborn-bird) in Master Mode
        * Several vanilla enemies can now drop new pets
            * Lamias drop [Shaking Snake Pot](./Items;-Pets#small-snake)
            * Betsy drops [Parasite Container](./Items;-Pets#metroid)
            * Empress of Light drops [Bottle of Assorted Fairies](./Items;-Pets#fairy-swarm)
            * Eye of Cthulhu drops [Bottle of Restless Eyes](./Items;-Pets#swarm-of-cthulhu)
            * Queen Slime drops [Playful Slimelings](./Items;-Pets#playful-slimelings) and [Bottled Cute Queen Slime](./Items;-Pets#cute-slimes)
        * Several new pets can now be obtained
            * [Archaic Storage Device](./Items;-Pets#number-muncher)
            * [Godly Torch](./Items;-Pets#godly-torch)
            * [K-II Meter](./Items;-Pets#vengeful-invaders-ghost)
            * [Dynamite Carrot](./Items;-Pets#explosive-bunny)
            * [Odd Mechanical Device](./Items;-Pets#strange-robot)
            * [Ornery Shrimp](./Items;-Pets#metroid#prehistoric-shrimp)
            * [Suspicious Nugget](./Items;-Pets#suspicious-nugget)
    * Weapons
        *  [Satchel of Goodies](./Items;-Weapons#satchel-of-goodies)
* REMOVALS
    * Items
        * Anomalous Wings
        * Loot Magnet
        * Peace Candle in a Balloon
        * Water Candle in a Balloon
        * Bipolar Candle in a Balloon
        * Large Megalodon Tooth
        * Observing Eye
        * Origami Crane
        * Origami Hat
        * Origami Manual
    * NPCs
        * Larger variant of Megalodon removed, smaller variant name simplified to 'Megalodon'
        * Regular variants of Walking Tombstone
        * Anomalocaris
        * Giant Anomalocaris
        * Blood Shark
        * Juggerllusc
        * Megashark
        * Opabinia
        * Reaver Shark
        * Reaver Shark Pup
        * Sawtooth Shark
        * Sawtooth Shark Pup
        * Shark Head
        * Sharkron Pup
        * Slimefish
        * Whale Shark
        * Whale Shark Pup
        * Crystal Serpent
        * Toxikarp
        * Bladetongue
        * Deep Salamander
        * Walking Chest
        * Unfortunate Delver
        * Zombie Florist
        * Flying Spider
    * Bosses
        * Foldfish
------------
Sep 08, 2020 (1.3.1.2)
------------
**==Latest (and last) 1.3 version==**

Major and minor bugfixes, and an update to newest Boss Checklist version

* FIXES:
    * Probes from Tiny Destroyer will now also teleport if player teleports
    * Soul Harvester's Talons now retract fast enough
    * Costume Dresser is now breakable in multiplayer

* CHANGES:
    * Jellied Ale has increased effect the more modded NPCs are added by other mods. Expect even more Cute Slimes to spawn

* REMOVALS:
    * Healing Drone item (deprecated) is now fully removed

* MISC:
    * Updated boss entries to newest Boss Checklist version

------------
May 28, 2020 (1.3.1.1)
------------
Tweaks to things we forgot to include in the previous version
* Spazmatism pet from [Tiny Twins](./Items;-Pets#tiny-twins) will now be much closer to the player to resemble the original
* All drones summoned by [Drone Controller](./Items;-Weapons#drone-controller) are now worth 1 minion slot (Missile and Heavy were 2 previously)

------------
May 15, 2020 (1.3.1)
------------
Updated to tModLoader 0.11! Contains a few bugfixes, sprite touch-ups and some new tiles and summoner weapons!

* FIXES:
    * Most accessories dropped from NPCs can now drop with prefixes on them
    * Fix some pets glitching out when enemies were nearby
    * Fix some NPCs with the slime AI that glitched into the ground
* CHANGES:
    * Modified the sprites for the following Items:
        * Breath of Spazmatism
        * Extend-o-Net
        * Golden Extend-o-Net
        * Origami Manual
        * Sight of Retinazer
        * Sigil of Last Stand
        * Soul Harvester Wings
        * Tome of Shadowflame Skulls
    * Modified the sprites for the following NPCs:
        * Blood Shark
        * Chunky's Eye
        * Deep Salamander
        * Juggerllusc
        * Meatball's Eye
        * Whale Shark
    * Modified the sprites for the following Pets:
        * Chunky and Meatball
        * Docile Demon Eye
        * Observing Eye
        * Tiny Twins
    * Cute Gastropod now hostile instead of friendly
    * Cute Slime (Overworld/Forest) spawn chance slightly reduced
    * Cute Dungeon Slime now drops Golden Key most of the time
    * Giant Anomalocaris spawn rate and its drops slightly increased
    * Soul Harvester won't spawn randomly now
        * Instead, until Soul Harvester is defeated, every dungeon enemy has a 0.5% chance to drop Idol of Decay
        * One per game session, so it won't clutter the inventory
    * Config is now integrated into "Mod Configurations"
    * Everburning Candle (and its counterparts) now only apply with 20% chance (guaranteed before)
* ADDITIONS:
    * Weapons
        * [Magic Slime Sling](./Items;-Weapons#magic-slime-sling)
            * Earlygame summoner weapon, summons up to three (more with additional minion slots) short lived magic slimes when the magic gel hits something. Can only be used horizontally
        * [Drone Controller](./Items;-Weapons#drone-controller)
            * Command an army of drones, aiding you in battle both offensively and defensively
                * Basic Laser Drone
                * Heavy Laser Drone
                * Missile Drone
                * Healing Drone
                * Shield Drone
            * Unlock them by defeating The Destroyer for [Drone Components](./Items;-Consumables#drone-components) and then crafting the wanted drone type unlockable
    * Enemies
        * Cute Slimes can sometimes carry items that get dropped when killed or cought
    * Pets
        * Several vanilla enemies can now drop new pets
            * [Tiny Eater of Worlds](./Items;-Pets#tiny-eater-of-worlds)
            * [Tiny Destroyer](./Items;-Pets#tiny-destroyer)
        * Several modded enemies can now be captured as pets 
            * [Animated Tome](./Items;-Pets#animated-tome)
    * Pet Vanity
        * New [Cute Slime vanity items](./Items;-Pet-Vanity#available-items) have been added
            * Cute Top Hat
            * The staff got a new type: 'Magic'
    * Tiles
        * [Cute Slime Statue](./Items;-Placeable#cute-slime-statue)
            * Spawns all the forest biome cute slimes, not catchable
        * [Wyvern Campfire](./Items;-Placeable#wyvern-campfire)
            * Keeps wyverns away and negates knockback from harpy feathers
        * [Costume Dresser](./Items;-Placeable#costume-dresser)
            * Works like the [Costume Suitcase](./Items;-Pet-Vanity#how-to-use-1), saves an inventory slot
* REMOVALS:
    * Removed deprecated Pet Vanity items that only vary in color
    * Removed summoning items of legacy appearance Cute Slimes  
    * Healing Drone item is now deprecated, craft it into the unlock for the Drone Controller
* MISC:
    * Cute Slimes now show up as "rare creatures"
    * Soul Harvester
        * You can now use [Loose Dungeon Souls](./Items;-Materials#loose-dungeon-soul) while he is alive to spawn them for the Soul Harvester to eat
        * Statue summoned NPCs don't drop souls
        * Some loot (accessories and souls) drops more the more players are present during the fight

------------
Apr 19, 2019 (1.3.0)
------------
Huge update dedicated to pets, and a whole bunch of bugfixes

* FIXES
    * Toxikarp now properly spawns only in hardmode
    * Ever*** Candles don't spam as much dust anymore when used with boomerangs or other mods' damage classes
    * Pets added by this mod no longer lag behind when the player's position drastically changes (e.g. teleporting)
    * Minions summoned by the Slime Handler Knapsack will benefit from damage or knockback boosts now
    * Minions summoned by the Slime Handler Knapsack won't get stuck if summoned standing next to a wall
    * Fixed pvp bug with empowerment flask
    * Fixed the tooltip order of items that can have modifiers
    * Improvements to pet and minion hitboxes
    * Bipolar Buff now works properly (it was using the calming potion effect instead of the peace candle effect before)
    * Massive Bundle of Balloons now gives the "summon bee when hit" buff from the Honey Balloon
    * Star in a Balloon and Star Wisp Balloon now don't stack with the "Star in a Bottle" buff
    * Fixed Costume Suitcase bug when both left and right-clicking
    * Added gore to enemies that didn't have any
    * Harvester Wings now match the color of the Soul Savior armor set
    * Mini Fishron now matches the appearance selected by its owner in Multiplayer

* CHANGES
    * Cute Slimes' sprites have been rounded out a bit, and given a better animation
    * Cute Slimes' Vanity system has been reworked, your current costume will be reset (See [Items: Pet Vanity](./Items;-Pet-Vanity) for more information)
    * Cute Slimes are now disabled from spawning naturally per default. You can now get them to spawn (or increase their spawn rate) by using the Jellied Ale potion (See [Config](./Config) for more information)
    * Resprited Megalodon-related enemies and pets
    * Reworked Slime Handler Knapsack (See ADDITIONS)
        * Damage reduced by 30%, but added new unlockable type that does more damage, and an alternative type
        * Recipe much cheaper now
    * Increased damage of Breath of Spazmatism from 20 to 27
    * Decreased damage of Everglow Lantern by 1x2
    * Decreased first encounter chance of Soul Harvester from 33% to 20%
    * Pocket Sand now craftable at a work bench instead of by hand
    * Reworked Companion Soul recipe
        * Now only the light pet version has a proper recipe, and allows conversion between the light pet and the pet 
variant
    * Brain of Confusion pet is now dropped from Brain of Cthulhu, removed recipe

* ADDITIONS
    * Accessories
        * Added [consolation prizes](./Items;-Accessories#consolation)
            * Awarded after losing to a vanilla boss 5 times in a row
            * 15% reduced damage taken from the boss
            * Immunity to its debuffs while the boss is alive
            * After you beat the boss, the accessory disappears from your inventory, regardless if you had it equipped or not
        * Added [Crazy Bundle of Assorted Balloons](./Items;-Accessories#crazy-bundle-of-assorted-balloons)
    * Pet Vanity
        * Added [Knitting Set](./Items;-Materials), a crafting component for (almost) all Cute Slime vanity items, craftable with 15 Silk at a Loom
        * New [Cute Slime vanity items](./Items;-Pet-Vanity#available-items) have been added
            * Cute Bunny Ears
            * Cute Knight's Breastplate
            * Cute Swallowed Key
            * The following got new colors to choose from: Hair Bow, Bow, Mittens, Kitchen Knife, Knight's Helmet, Knight's Shield, Knight's Sword, Paladin's Mace, Spartan's Spear
    * Pets
        * [Cute Slime](./Items;-Pets#cute-slime) roster has been increased
            * Corrupt, Crimson, Dungeon, Ice, Illuminant, Jungle, Lava, Princess, Sand and Toxic
            * Spawn conditions can be found [here](./NPCs;-Common-Entities#cute-slimes)
        * [Ocean Slime](./NPCs;-Common-Entities#ocean-slime) now spawns in four variants; Blue, Shark, Squid, and Jellyfish
            * Captured Ocean Slime can change between these four appearances with a Costume Suitcase
        * Several vanilla enemies can now drop new pets
            * [All vanilla bosses](./Items;-Pets#dropped-by-bosses) except Eater of Worlds, The Destroyer, and DD2 Event ones
            * [Baby Antlion](./Items;-Pets#baby-antlion)
        * Several new pets can now be crafted 
            * [Drumstick Elemental](./Items;-Pets#drumstick-elemental)
            * [Possessed Goldfish](./Items;-Pets#possessed-goldfish)
    * Consumables
        * Added [Enhanced Hunter Potion](./Items;-Consumables#enhanced-hunter-potion)
            * Does everything the regular Hunter Potion does, but better
            * Shows enemies outside of your screen via an indicator
        * Added [Jellied Ale](./Items;-Consumables#jellied-ale)
            * Increases the spawn rate of Cute Slimes
            * (See [NPCs: Common Entities](./NPCs;-Common-Entities#cute-slimes) for more information)
    * Weapons
        * [Slime Handler Knapsack](./Items;-Weapons#slime-handlers-knapsack) got an upgrade
            * Similar to Everhallowed Lantern, it gives you the option to summon three types of minions:
Regular, Assorted, and Spiked Slimes
            * Assorted Slimes are an assortment of this mods' slimes, including Joyous Slime, Meatball and new ones
            * Spiked Slimes are unlocked after you beat Plantera; They are stronger and shoot spikes that do additional damage, which makes them especially useful during invasions
        * Added [Plague of Toads](./Items;-Weapons#plague-of-toads)
            * Similar to Crimson or Nimbus Rod
            * Much weaker but can be obtained early

* REMOVALS
    * Removed these two items in favor of the Costume Suitcase that was added last update
        * Demon Eye Contact Case
        * Tiny Prince's Tiny Crown
    * Removed recipes for Pet Vanity items that only vary in color
        * Migration recipes to the new system are available
    * Removed legacy appearance Cute Slimes
        * In favor of the newly added ones
        * Summoning item can be crafted back into the regular Cute Slime appearance

* MISC
    * Soul Harvester
        * Added Dungeon Soul to the Soul Harvester loot table for RecipeBrowser (it will still only spawn the NPC version upon death)
        * The Soul Harvester's position will be shown at the edge of the screen if he is out of vision for easier locating
        * Hovering over the Dungeon Souls and the Soul Harvester shows additional information
        * Soul Harvester's eating process can now be interrupted by catching the eaten soul in time
    * Hovering over Chunky's/Meatball's Eye tells you to catch it with a net
    * Added compatibility with Terraria Overhaul Mod to have the [Extendo-Net](./Items;-Tools#extendo-net) appear on the Quick Use selection

-------------
Mar 08, 2019 (1.2.3.0)
-------------
* FIXES
	* Sigil of Emergency also spawns a helper soul when damaged by a hostile projectile
	* Everhallowed Lantern selection doesn't despawn the last spawned minion anymore
	* Everhallowed Lantern works as expected when used in pre-HM
	* Pet Vanity now properly syncs in multiplayer
	* Pet Vanity now properly aligns in the rare cases it didn't
	* Empowering Flask buff now applies to already summoned minions
	* Adjusted many things behind the scenes to make stuff work better
	* Strange Slime now spawns in one of four variations as intended
	* Improved Dungeon Soul spawning during the Harvester boss fight, as well as the conversion from inert to awakened when killed
	* Fixed unexpected PvP bug with candle accessories; will not apply debuffs on enemy players

* CHANGES
	* Bottled Cute Slimes are now named "Bottled Cute (color) Slime"
	* Cute Slime enemies and Cute Slime pets look 1:1 when next to one another now
	* Flying Spider is now smaller and less horrifying
		* It's still the stuff of nightmares though
	* Everhallowed Lantern has a new UI for picking which soul you wish to summon
		* Right Click while the Everhallowed Lantern is selected to see all possible minions
		* Minions you can not use will tell you how to unlock them
	* Pet vanity items that changed the entire sprite have rolled into one new item; Costume Suitcase
		* Previous items associated with the above pets are no longer craftable
		* You may craft those that you still have into the new Costume Suitcase
	* Soul Savior Armor set bonus now also empowers minions summoned by the Everhallowed Lantern (30% damage increase)
	* Increased jump height of Harvester's first stage
	* Soul of Sight minion summoned by the Everhallowed Lantern now has increased invincibility frame length by 40%, but causes the 'Cursed Inferno' twice as often
	* Stone Soldier health reduced by 50% and spawn rate reduced by 20%

* ADDITIONS
	* Configuration File
		* Added a config file found in your "ModLoader/Mod Configs/" folder
			* You can disable or enable certain content here
			* Read the Wiki entry for more information
	* Pet Vanity
		* Added Costume Suitcase, an item that lets you pick appearances for any eligible pet from this mod
			* Crafted at any Anvil with Iron Bar x10 + Silk x50
			* Can also be crafted using one of the previous pet vanity items
		* Added new appearances to several pets, found when using the Costume Suitcase
			* Abeemination
			* Cursed Skull
			* Docile Demon Eye
			* Lil' Wraps
			* Mini Fishron
			* Personal Moon
			* Pigronata
			* Queen Larva
			* Vampire Bat
			* Young Harpy
			* Young Wyvern
		* Added new costumes for Cute Slimes
			* Cute Knight Helmet
			* Cute Knight Shield
			* Cute Knight Sword
			* Cute Knight Wizard Hat
			* Cute Paladin's Mace
			* Cute Spartan's Spear
	* Pets
		* Several modded enemies can now be captured as pets
			* Chunky
			* Fairy Slime
			* Horned Slime
			* Joyous Slime
			* Meatball
			* Ocean Slime
			* Sting Slime (both colors)
			* Turtle Slime
		* Several vanilla enemies can now drop new pets
			* Any Mummy can drop Gilded Coffin
			* Duke Fishron drops Soggy Fish Cake
			* King Slime drops Bottled Prince Slime
			* Illuminant Slime drops Bottled Illuminant Slime
			* Rainbow Slime drops Bottled Rainbow Slime
			* Wall of Flesh drops Wall Fragment
		* Several new pets can now be crafted
			* Bottled Moon, a miniature version of your world's current moon
				* Crafted at a Crystal Ball with Bottle x1 + Moon Stone x1 + Sextant x1
			* Bottled Sun, a miniature version of your world's current sun
				* Crafted at a Crystal Ball with Bottle x1 + Sun Stone x1 + Hellstone x25
			* Bottled Sun and Moon, a combination of both the Bottled Moon and Bottled Sun
				* Crafted at a Crystal Ball with Bottled Moon x1 + Bottled Sun x1
			* Healing Drone, a light pet which heals you for 0.75 HP/s when under 50% health
				* Crafted at any Hardmode Anvil with Drone Parts x1 + Wire Bulb x1 + Life Crystal x1 + Wire x5 + Cog x5
	* Weapons
		* Added Guide Voodoorang, a boomerang version of the Guide Voodoo Doll
			* Crafted at a Demon Altar with Guide Voodoo Doll x1
			* Functions as a normal boomerang
			* Functions as a normal Guide Voodoo Doll when it touches lava
				* The item stays in your inventory, but the projectile disappears rather than returning to you
	* Vanity Armor
		* Added Pretty Mask
			* Crafted at a Loom with Silk x50 + Feather x1
			* 'Goes well with a red scarf, red gloves, red boots, and your birthday suit'

* REMOVALS
	* Removed all instances of Unconscious Demon Eye pets and items
	* Removed crafting recipes for the following items:
		* Demon Eye Contact Case
		* Tiny Prince's Tiny Crown
	* The following content will be removed in the next update:
		* Demon Eye Contact Case
		* Tiny Prince's Tiny Crown

* MISC
	* Updated the wiki found on our Github
	* Homepage is now our Github repository
		* The wiki's homepage has a link to our thread on the Terraria forums, if you need to report issues
	* You can now report issues ingame if you have "Mod Helpers" installed

-------------
Feb 08, 2019 (1.2.2.0 + 1.2.2.1)
-------------
We actually did a lot more than we planned for this update, as it was originally just going to be a small update. That clearly didn't happen! We may have missed some things on the changelog, but rest assured that nothing was broken (hopefully)!
* FIXES
	* Adjusted names and tooltips so that they say the correct things
	* Crystal Serpent (NPC) now properly drops the Crystal Serpent weapon
	* Spawned Companion Soul from the Sigil of Emergency now despawns properly on player death
	* Soul Harvester now despawns if all players die while in his first two forms
	* Soul Harvester now does not scale in size in conjunction with the mod "Prefixes For Enemies"

* CHANGES
	* ACCESSORIES
		* Updated Tooltips for accessories dropped by Soul Harvester
		* Halved summon damage increase of Sigil of Emergency

	* ARMOR
		* Updated Soul Harvester Mask sprite

	* NPCS
		* Bladetongue received a sprite update
			* Now looks cute(?)
		* Bloated Bait Thief received a minor sprite update
		* Bloated Bait Thief now flees when the player enters the water near it
		* Cute Slime NPCs received a minor sprite update
		* Stone Soldier received a minor overhaul
			* Now attacks while moving rather than stopping to swing
			* Attack damage reduced to balance his new mobility
			* Now capable of jumping
			* Gets stuck far less often
		* Toxikarp received a sprite update

	* CONSUMABLES
		* Empowerment Flask no longer resets if you avoid damage via Titanium Armor

	* PETS
		* Cute Christmas Hat received a sprite update
			* Also matches the Cute Slime it fits on
		* Cute Crowns, both Gold and Platinum, recevied a minor sprite update
			* Also matches the Cute Slime it fits on
		* Cute Slime Pets received a minor sprite update
			* This allows for easier customization for Cute Slime accessories
		* Unconscious Demon Eye (Red, Eye) renamed to Docile Demon Eye
		* Unconscious Demon Eye pets' recipes removed
			* They will be phased out in the future, see Additions below
		* Unconscious Demon Eye pets now craft into Docile Demon Eye, so please swap over when you can
			* They will be phased out in the future, see Additions below
		* Young Wyvern animations updated
			* Now runs on the ground with you instead of flying all the time

	* PET ACCESSORIES
		* All pet accessories now show tooltips that explain where the item is equipped
		* Legacy appearance for Cute Slimes will no longer show accessories
			* This is due to how the accessories are designed around the new slimes instead
		
* ADDITIONS
	* Added Companion Soul
		* Pet version of the Light Pet, allowing you to have two souls follow you now
		* Same crafting recipe as the light pet
	* Added Everhallowed Lantern
		* 28 summon damage (Default)
		* Extremely weak knockback (Default)
		* Uses 10 mana
		* Summons a Soul to fight for you
		* Right click to cycle through available forms
		* Fight mechanical bosses to unlock new minions
			* Freed : Default, as strong as two of Everglow Lantern's minions
			* Might : Post-Destroyer, highest damage and knockback
			* Sight : Post-Twins, clings to enemies and can inflict Cursed Inferno
			* Fright : Post-Skeletron Prime, can inflict Ichor or Poison on hit
		* Recipe: Crafted at any Hardmode Anvil with Everglow Lantern x1 + Soul of Light x5 + Soul of Night x5
	* Added Green Thumb, a consolation prize for losing to Plantera too often
		* 15% reduced damage taken from Plantera
		* Immunity to poison while Plantera is alive
		* 'git gud'
		* Awarded after losing to Plantera 5 times in a row
	* Added Harvester Wings
		* Allows flight and slowfall
		* Increases your max number of minions
			* One extra minion
		* 5% increased summon damage
		* Crafted at any Hardmode Anvil with Bone x25 + Soul of Flight x10 + Freed Dungeon Soul x10 + Desiccated Leather x2
	* Added Legendary Wooden Sword
		* Same stats as Iron Shortsword
		* Weak weapon that drops from false sword shrines
		* Joke weapon
	* Added True Legendary Wooden Sword
		* Same stats as Cobalt Sword
		* Fires an arcing projectile that's pretty weak
		* Recipe: Crafted at any Hardmode Anvil with Legendary Wooden Sword x1 + Broken Hero Sword x1
		* Joke weapon
	* Added Slime Handler's Knapsack
		* 36 summon damage
		* Weak knockback
		* Uses 10 mana
		* Summons a friendly Slime from your Knapsack to fight for you
			* 17 possible slimes with both spiked and non-spiked variants
		* Recipe: Crafted at any Hardmode Anvil with Slime Crown x1 + Gel x999 + Soul of Light x10 + Soul of Night x10
	* Added Soul Savior Garb armor set
		* Hardmode armor crafted post-Plantera
		* Set Bonus: Reflects contact damage based on the number of total available minion slots and your minion damage increase
	* Added Slime Beacon
		* Placeable object that activates the Slime Rain background
		* Sold by Party Girl after defeating King Slime
	* Added Demon Eye Contact Case
		* Use to switch your Docile Demon Eye pet's appearance
			* Cycles through twelve appearances
			* Unconscious Demon Eye pets will be removed in the next build
			* Make sure to switch over to Docile Demon Eye before then
		* Recipe: Crafted at any Anvil with Lens x11
	* Added Tiny Prince's Tiny Crown
		* Use it to add or remove a crown from your Lifelike Mechanical Frog
		* Recipe: Crafted at any Anvil with Gold Bar x1
	* Added Abeemination
		* A cute little Abeemination pet that follows you around
		* Recipe: Crafted at a Demon Altar with Abeemination x1 + Life Fruit x1
	* Added Pigronata pet
		* A pigronata you chose not to bust
		* Crafted at a Demon Altar with Pigronata x1 + Life Fruit x1
	* Added Queen Larva
		* A tiny Queen Bee larva that happily follows behind you
		* Drops from Queen Bee on any difficulty
	* Added Cobballoon
		* Vanity accessory
		* Recipe: Crafted at a Tinkerer's Workbench with Shiny Red Balloon x1 + White String x1 + Stone Block x25
	* Added gore to several enemies
		* Giant Golden Grasshopper
		* Giant Grasshopper
		* Soul Harvester
		* Stone Soldier
		* Unfortunate Delver
		* Walking Chest
		* Walking Tombstone

* REMOVALS
	* Baby Ocram no longer has a crafting recipe

-------------
Jan 17, 2019 (1.2.1.2)
-------------
* FIXES
	* Removed a debug text line that pops up under certain conditions
	* Dust from the Everburning candle accessories now shows up properly in multiplayer

* CHANGES
	* Empowerment Flask duration increased by 33%

-------------
Jan 16, 2019 (1.2.1.1)
-------------
* FIXES
	* Small fixes to Soul Harvester

* ADDITIONS
	* Added support for Boss Checklist
		* Soul Harvester shows up as a Miniboss

-------------
Jan 15, 2019 (1.2.1)
-------------
Major Content Update #2
Hours upon hours have gone into making this update between the two devs, and the results are in; this is a big update!

* FIXES
	* Simplified Contents for ease of reading
		* Expanded slightly upon certain criteria
		* Consolidated enemies and pets with multiple similar appearances
	* Fixed Stone Soldier's hitbox
	* Cute Rainbow Slime texture issues fixed
	* Lots of code cleanup
	* Massive File size reduction
		* Smaller filesize, same great quality
	
* CHANGES
	* Many items' sell values updated
		* Sell values reflect an additive value based on the prices of the combined items
		* Items that are not the result of combinations tend to be cheap, as to avoid giving the player an unfair amount early on
	* Anomalous Wings now act like Flippers, but with the added benefit of slowfall and uninhibited movement in water
	* Chunky and Meatball NPCs spawn more often
	* Chunky and Meatball (Pet) now spawns both named eyes as separate entities
		* No more red string of fate
	* Cute Slime sprites updated
	* Cute Slime spawn rate halved
	* Juggerllusc has received a minor overhaul
		* Stats redistributed, now much less annoying
		* Can drop Flippers and Diving Helmet instead of Purple Mucos
	* Stone Soldier slightly upgraded
		* Drops a gem based on the color of its eyes
			* Does not include Amber
		* The deeper you go, the rarer the gems
			* Amethyst is most common, Diamond is rarest
	* Bipolar Candle in a Balloon now has a buff icon to let you know it's working
		* It still doesn't actually do anything
			* This is a feature
				* Seriously

* ADDITONS
	* Accessories:
		* Everburning Candelabra, a combination of all four Everburning Candle accessories
		* Sigil of Emergency, an accessory that gives you an extra minion slot and spawns a temporary minion when at critically low health
		* Sigil of Pain Suppression, an accessory that gives you increased defense and rapid health regeneration when at critically low health
			* Has a cooldown of 10 minutes, reflected in its tooltip after activated
		* Sigil of Retreat, an accessory that sends you home with 100 health when you would have died
			* Has a cooldown of 10 minutes, reflected in its tooltip after activated
		* Sigil of Last Stand, a combination of Sigil of Pain Suppression and Sigil of Retreat
			* Shares the same cooldowns as both material items
			
	* Armor:
		* Soul Harvester Mask, a boss mask that drops from Soul Harvester
	
	* Tools:
		* Extendo*Net, a bug net capable of reaching much farther at the cost of slower speed
		* Golden Extendo*Net, a golden bug net capable of reaching much farther at the cost of slower speed
		
	* Pet Accessories:
		* Vanity items can be crafted for your Cute Slime pets
			* All items are crafted at a Loom with 15 Silk
		* A whole bunch of them; read the Contents to see all of the available vanity items
			
	* Pets:
		* Companion Soul, a calm soul that lights the area around you
		* Bottled Slime, newly sprited versions of the Cute Slime pets
			* You can swap between their old and new appearances at a Solidifier
		* Goblet Battle Standard, summoning a tiny goblin that eagerly follows you
		* Unconscious Laser Eye, a new set of pet Demon Eyes based on Retinamini
			* Comes in Red, Green, and Purple variants
		
	* Potions:
		* Empowerment Flask, a flask that increases your damage dealt over time as you avoid taking damage
			* Taking damage resets the effect, but not its timer
	
	* Weapons:
		* Pocket Sand, a thrown clump of sand that often confuses would*be attackers
		
	* Misc:
		* Loose Dungeon Soul, Dungeon Souls captured with a net during the Soul Harvester encounter
		* Freed Dungeon Soul, Dungeon Souls captured with a net that are expelled from Soul Harvester upon defeating it
		* Desiccated Leather, chunks of disgusting green leather dropped by Soul Harvester
		* Idol Of Decay, used to manually summon Soul Harvester in its first stage
			* Must be used in the Dungeon
		
	* NPCs:
		* Soul Harvester, a new mini boss in the Dungeon
			* Starts off invincible, and throws bones at you to deter you from bothering it
			* Killing nearby enemies releases Loose Dungeon Soul that Soul Harvester will seek out and devour
			* After eating a total of 15 souls, it becomes a Mini Boss
			* Defeat it to earn Desiccated Leather and Freed Dungeon Soul
		* Bladetongue, a fish that spawns in Hardmode Crimson water that drops the weapon of the same name
		* Crystal Serpent, a fish that spawns in Hardmode Hallow water that drops the weapon of the same name
		* Laser Eye, a new set of Demon Eyes that begin spawning after The Twins have been defeated
		* Toxikarp, a fish that spawns in Hardmode Corruption water that drops the weapon of the same name
		
-------------
Dec 02, 2018 (1.1.0)
-------------
* NEWS:
   * Teamed up with the dev of ItemMagnetPlus!
     * All the new coding is thanks to him!
   * Due to changes in code, all previously obtained items are now obsolete.
     * You'll need to reobtain all the stuff you previously found.
     * This is for a better future.
   * Due to changes in code, the current version 1.1 will be the last update.
     * You will need to download a newer mod with the same name in the future.
     * You can stay on version 1.1, but I greatly suggest downloading the future update as well.
     * This change is to help my coder do things easier on his end. My coding was...atrocious.
   * Major changes to various things!
     * I probably missed something, but know that there's a lot of changes for the better!

* ADDITIONS:
   * Foldfish boss implemented!
     * Spawned by using an Origami Manual, dropped uncommonly by Animated Tome.
     * Drops two vanity items; Origami Hat and Origami Crane.
     * It's a joke boss based on a typo during discussions while working on coding.
   * Breath of Spazmatism implemented!
   * Sight of Retinazer implemented!
   * Chunky's Eye, an NPC that spawns from Chunky when it is defeated! Catch it with a net!
   * Meatball's Eye, an NPC that spawns from Meatball when it is defeated! Catch it with a net!
   * Cute Christmas Slime, a seasonal Cute Slime with a ribbon with a matching pet! Catch it with a net!
   * Cute Gastropod, a harmless new addition to the Hallow with a matching pet! Catch it with a net!
   * Young Harpy, a harmless new addition to the Sky with a matching pet! Catch it with a net!
   * Megalodon pets! Defeat each Megalodon for a pet!

* CHANGES:
   * Animated Tome overhauled
     * Spawn rate fixed, only two Tome NPCs now
     * One tome changes color every time it spawns, rather than a bunch of recolored NPCs
     * Both tomes give off sparkles as they fly
       * Animated Tome has cloudy blue sparkles
       * Animated Spell Tome has more subdued golden sparkles
   * Bass and Cloudfish now attempt to flee when you enter the water
   * Walking Chest and Walking Tombstones actually walk at night now.
   * All variants of Demon Eye are now affected by the Demon Eye Banner
   * Mini Ocram overhauled.
     * Announces when it spawns
     * Now fires Demon Scythes, and attacks through walls
     * Has an after image effect
   * Deep Salamander now attacks faster
   * Little Megalodon overhauled
     * Announces when it spawns
     * Stats redone to not be so unreasonable
     * Hitbox reduced as to not telepathically kill you
     * Now drops a Small Megalodon Tooth, which summons a cute little shark that follows you
   * Megalodon overhauled
     * Announces when it spawns
     * Stats redone to not be so unreasonable
     * Moves Slower than other sharks
     * Hitbox reduced as to not telepathically kill you
     * Now drops a Large Megalodon Tooth, which summons a cute "tiny" Megalodon that follows you
   * Everburning Candle accessories now show dust when used with many weapons
     * There are some weapons that don't show dust, but the debuffs will still be applied normally
     * Vanilla examples include Minishark, Chlorophyte Shotbow, and Vampire Knives
   * Breath of Spazmatism finally working
     * Fires MUCH faster than a regular flamethrower
     * 33% chance to not consume ammo. You'll run out very fast otherwise
     * Uses Gel as ammo
   * Infinity Rocket doesn't always destroy tiles when used
     * Snowman Cannon is an exception, as it destroys blocks by default
   * Major code cleanup
     * I got slapped on the wrist for my poor naming convention
   * Fixed some typos
   
-------------
Nov 26, 2018 (1.0.1.6 and previous)
-------------
* ADDITIONS:
	* Bass, harmless critter, town water. Drops Bass.
	* Lil' Reaver, weak ocean enemy. Very rarely drops Reaver Shark.
	* Lil' Sawtooth, weak ocean enemy. Very rarely drops Sawtooth Shark.
	* Lil' Whale, weak ocean enemy.
	* Little Megalodon, a much bigger shark. Hits much harder than a shark. Very rare spawn.
	* Megalodon, a much bigger Little Megalodon. WILL kill you if it catches you. EXTREMELY rare spawn.
	* Young Wyvern, crafted from a Wyverntail at any Workbench.
	* Everburning Candle, causes all player damage to also inflict fire damage.
	* Everburning Cursed Candle, causes all player damage to also inflict cursed fire damage.
	* Everfrozen Candle, causes all player damage to also inflict frostburn damage.
	* Everburning Shadow Candle, causes all player damage to also inflict shadowflame damage.
* CHANGES:
	* Whale Shark damage reduced to 0. They're gentle in real life, after all.
	* Whale Shark now has gore that matches its appearance.
	* Enemy spawn rates reduced, as they were too common.
* IN DEVELOPMENT:
	* Cute Gastropod.
	* Cute Harpy.
	* Breath of Spazmatism. Flamethrower coding still baffles me.
	* Sight of Retinazer. It's basically done, but I want it to release with Breath of Spasmatism.
	
-------------
Nov 20, 2018 (0.0.0.1)
-------------
Mod Released!