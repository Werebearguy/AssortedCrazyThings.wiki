## Update As We Work
This is basically where we will say what we're working on.

Current Status: Finalizing Release Candidate

## To-Do List: Both
* Test everything to make sure it's working right
* Search for typos and fix them when found
* Search for sprite issues and fix them when found

## To-Do List: direwolf420
* Final lap, see above

## To-Do List: Werebearguy
* Final lap, see above
* Make a screenshot of the UI for the Vanity selector in the Pet Vanity wiki page

-------------
Mar 08, 2019 (1.2.5.0) (latest version)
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

* CHANGES
	* Bottled Cute Slimes are now named "Bottled Cute (color) Slime" now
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
	* Ever*** Candle items do not deal damage to other players in Multiplayer
		* This caused all kinds of bugs, so we just removed it for now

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
			* Illuminant Slime drops Bottled Illuminant Slime
			* Rainbow Slime drops Bottled Rainbow Slime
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
			* Crafted at a Loom with Silk x50 + Red Husk x1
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