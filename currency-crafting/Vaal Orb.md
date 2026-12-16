# Vaal Orb
source: https://www.poe2wiki.net/wiki/Vaal_Orb
last_edit: 2026-09-18T11:39:33Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Vaal Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 35
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyCorrupt
|stack_size                              = 20
|description                             = Modifies an item unpredictably and Corrupts it
|help_text                               = Right click this item then left click an item to corrupt it. Corrupted items cannot be modified again.
|stack_size_currency_tab                 = 5000
|drop_text                               = Can also be obtained as a possible reward in the Trial of Chaos, and has a high chance to drop from Trial of Chaos bosses.
|release_version                         = 0.1.0
}}

Vaal Orb is a currency item that corrupts an item, modifying it unpredictably and preventing it from being further modified.

It also adds an exclusive (invisible) enchantment.

## Mechanics
{{main|Corrupted#Corruption outcomes}}

The outcomes of using a Vaal Orb depend on the item's class and rarity. Refer to the main article for specific outcomes.

{{Item acquisition}}

The Paquate's Mechanism is a Corruption Altar found in Jiquani's Sanctum in Act 3 that can replicate the effects of a Vaal Orb, corrupting an item.

## Related omens
These omens can be used alongside a Vaal Orb:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Vaal Orb%"
|large=1
|description=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* More Vaal Orbs are now found during the Trials of Chaos, and less often from other sources.
}}
{{Version history table row|0.2.0|
* Using a Vaal Orb on an item can no longer cause a modifier with a value of 1 to be reduced to 0.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Sister|poewiki}}
