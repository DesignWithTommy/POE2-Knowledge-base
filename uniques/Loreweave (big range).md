# Loreweave (big range)
source: https://www.poe2wiki.net/wiki/Loreweave_%28big_range%29
last_edit: 2026-08-09T03:01:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique body armours

{{for|the regular variant|Loreweave}}
{{Item
|rarity_id                               = unique
|name                                    = Loreweave
|class_id                                = Body Armour
|base_item                               = Ornate Ringmail
|explicit1                               = Adds (0-5) to (6-18) Physical Damage to Attacks
|explicit2                               = +(-200-400) to Accuracy Rating
|explicit3                               = +(-10-40) to maximum Mana
|explicit4                               = (-20-20)% increased Rarity of Items found
|explicit5                               = +(0-7)% to Quality of all Skills
|explicit6                               = (-15-15)% increased Cast Speed
|explicit7                               = Your Maximum Resistances are (50-82)%
|explicit8_text                               = 
|explicit8_random_list                   = {{Item random list mods|where=mods.domain=1 AND mods.generation_type=3 AND mods.id LIKE "%UniqueLoreweave%"}}
|flavour_text                            = The collector need not even speak. Each ring
regaled them with tales of his conquest.
|drop_text                               = Obtained by turning in 60 unique rings to Dannig after giving him the Journey to the East. The big range version requires at least one Ventor's Gamble to be used.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Loreweave is a unique Ornate Ringmail. The big range version requires at least one Ventor's Gamble to be used.

## Mechanics
{{main|Loreweave}}
{{ml|UniqueMaximumResistancesOverride1BigRange|display=stat_text}}: This will override maximum resistances after all other modifiers to maximum resistances. This modifier's value is unscalable.

Loreweave spawns with three random modifiers derived from various unique rings in the game. It can roll modifiers that do not come from any of the rings used to craft it. A Divine Orb will not reroll the ring modifiers on the item, only their values.

It is currently unknown how exactly the rings used for the recipe determine the ring modifiers it rolls. It seems to weigh results based on the rings used and will guarantee at least one of its mods will be based one of the rings used.

If the Loreweave has a You can only Socket 1 (Ruby/Sapphire/Emerald) Jewel in this item mod, one of its augment sockets will turn into a jewel socket.

Using any number of foil rings does not result in a foil Loreweave.

### "Big range" modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.generation_type=3 AND mods.id LIKE "%BigRange%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

{{Item acquisition}}

To unlock the ability to craft a Loreweave, you must find the Journey to the East quest item in a Grand Expedition encounter. The item can be given to Dannig at Ruins of Kingsmarch, which will add a new option called "A Garment of Rings", opening an interface where you can place 60 unique rings into to forge a Loreweave. This process can be repeated to craft multiple Loreweaves.

## Version history
{{Version history table header}}
{{Version history table row|0.5.2|
* The Runemastered Ornate Ringmail Body Armour basetype now has 725 Armour, 206 Energy Shield, and 130 Ward (previously 210 Armour, 60 Energy Shield, 112 Ward).
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}
