## Update As We Work
This is basically where we will say what we're working on.

Current Status: Working on things

## To-Do List: Both
* Fix stuff as necessary
* Update wiki with new content
* Recipe for Healing Drone, mention in the wiki that it's expert mode only
* Update set bonus and desc of soul savior armor and everhallowed lantern before next update on the wiki
* Update description of Everhallowed Lantern with the new functionality and tooltip on the wiki
* Remove any "not working in MP" mentions on the wiki (except Slime Beacon)
* Add prices for newly added items
* Go through all items and update their tooltips/stats/everything on the wiki
* remove the (NOT YET IMPLEMENTED) stuff on the wiki when it comes up anywhere

## To-Do List: direwolf420
* UI for pet accessories
    * add reversed recipes, refactor system

## To-Do List: Werebearguy
* more pet sprites
* add remaining alt sprites on the wiki on the `Items: Pets` page, add an "Appearance can be changed with Costume Suitcase" lin in addition to the "summoned via..." line

## Absolute Lowest Priority
* Find out how to create a structure on world gen (do we need this still?)
* Make Mummy Pet for the one guy (Taking a while to make a nice design)
* Brainstorm ideas for more drones
* Slime Handler Knapsack Upgrade, item, recipe, texture, minion textures (same as previous ones?, new ones) + modded NPC ones (i.e. chunky)
* Make everything not multiplayer compatible actually compatible
    * Slime beacon
* Better water candle

***

## Premature Changelog
* FIXES
	* Sigil of Emergency also spawns a helper soul when damaged by a hostile projectile
	* Everhallowed Lantern selection doesn't despawn the last spawned minion anymore
	* Everhallowed Lantern works as expected when used in pre-HM
	* Pet Vanity now properly syncs in multiplayer
	* Pet Vanity now properly aligns in the rare cases it didn't
	* Empowering Flask buff now applies to already summoned minions
	* Increase jump height of Harvester's first stage
	* Adjusted many things behind the scenes to make stuff work better
	* Strange Slime now spawns in one of four variations as intended

* CHANGES
	* All (non-slime) Pet Vanity items have been rolled into one new item; Costume Suitcase
		* Click and hold with your mouse to see the available appearances for the following pets:
			* Docile Demon Eye
			* Lifelike Mechanical Frog
			* Inert Skull (Not yet implemented) (**REMOVE THESE WHEN RELEASED**)
			* Soggy Fish Cake (Not yet implemented)
			* Wyverntail (Not yet implemented)
			* Bottled Moon (Not yet implemented)
		* Left click to change vanity pet appearance, right click to change light pet appearance
		* Demon Eye Contact Case and Tiny Prince's Tiny Crown are being phased out in favor of this one-for-all item
		* Their recipes have been removed as a result
		* Any Pet Vanity item that you may have can be crafted into a Costume Suitcase
	* Bottled Cute Slimes are now named "Bottled Cute (color) Slime" now
	* Flying Spider is now smaller and less horrifying
		* It's still the stuff of nightmares though
	* New UI for selecting minions with the Everhallowed Lantern
	* Soul Savior Armor set bonus now also empowers minions summoned by the Everhallowed Lantern (30% damage increase)
	* Soul of Sight minion summoned by the Everhallowed Lantern now has increased invincibility frame length by 40%, but causes the 'Cursed Inferno' twice as often
	* Reduced health of Stone Soldier by 50% and spawn rate by 20%

* ADDITIONS
	* Configuration File
		* Added a config file found in your "ModLoader/Mod Configs/" folder
			* You can disable or enable certain content here
			* Read the Wiki entry for more information
	* Pet Vanity
		* Added Costume Suitcase, an item that lets you pick appearances for any eligible pet from this mod
			* Recipe TBD
			* Can also be crafted using one of the previous pet vanity items
		* Added new appearances to several pets, found when using the Costume Suitcase
			* Inert Skull
			* Wyverntail
		* Added new costumes for Cute Slimes
			* Cute Knight Helmet
			* Cute Knight Shield
			* Cute Knight Sword
			* Cute Knight Wizard Hat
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
			* King Slime drops Bottled Prince Slime
			* Duke Fishron drops Soggy Fish Cake
			* Wall of Flesh drops Wall Fragment
			* Illuminant Slime (enemy) drops Bottled Illuminant Slime
			* Rainbow Slime (enemy) drops Bottled Rainbow Slime
		* Several new pets can now be crafted
			* Bottled Moon, a miniature version of your world's current moon
				* Crafted at a Crystal Ball with Bottle x1 + Moon Stone x1 + Sextant x1
			* Bottled Sun, a miniature version of your world's current sun
				* Crafted at a Crystal Ball with Bottle x1 + Sun Stone x1 + Hellstone x25
			* Bottled Sun and Moon, a combination of both the Bottled Moon and Bottled Sun
				* Crafted at a Crystal Ball with Bottled Moon x1 + Bottled Sun x1
			* Healing Drone, a light pet which heals you for 0.75 HP/s when under 50% health
				* Recipe TBD
	* Weapons
		* Added Guide Voodoorang, a boomerang version of the Guide Voodoo Doll
			* Crafted at a Demon Altar with Guide Voodoo Doll x1
			* Functions as a normal boomerang
			* When thrown as a weapon into lava, it spawns the Wall of Flesh if eligible, and returns to your inventory
	* Vanity Armor
		* Added Pretty Mask
			* 'Goes well with a red scarf, red gloves, red boots, and your birthday suit'

* REMOVALS
	* Removed all instances of Unconscious Demon Eye pets and items
	* Removed crafting recipes for the following items:
		* Demon Eye Contact Case
		* Tiny Prince's Tiny Crown

* MISC
	* Added images to the Wiki for most additions to the mod