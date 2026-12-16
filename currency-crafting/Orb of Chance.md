# Orb of Chance
source: https://www.poe2wiki.net/wiki/Orb_of_Chance
last_edit: 2026-10-06T15:20:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Orb of Chance
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 12
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyUpgradeRandomly
|stack_size                              = 10
|description                             = Unpredictably either upgrades a Normal item to Unique rarity or destroys it
|help_text                               = Right click this item then left click a normal item to apply it.
|stack_size_currency_tab                 = 5000
|release_version                         = 0.1.0
|recipe1_part1_item_name                 = Chance Shard
|recipe1_part1_amount                    = 10
}}

Orb of Chance is a currency item that can be used to randomly upgrade a normal item into a unique item, if possible, or destroys it.

## Mechanics
Orb of Chance cannot be used on base type items with no unique versions or only drop-restricted unique versions. Additionally, the base type's item level must be equal to or higher than the drop level of the unique for it to be eligible as an outcome. For example, Adonia's Ego has a drop level of 65, so attempting to chance a Siphoning Wand with a lower ilvl will fail. Note that using an Omen of the Ancients bypasses this ilvl restriction, allowing you to use Orb of Chance on items that would normally fail.

If no eligible uniques are available, it will display the error: {{c|normal|Item cannot increase in rarity.}} 

The chance of an item's success in upgrading into a unique or being destroyed depends on the relative unique item tier of the unique(s). Rarer uniques are less likely to be obtained.

## Related omens
These omens can be used alongside an Orb of Chance:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Orb of Chance%"
|large=1
|description=1
}}

{{Item acquisition}}

## Trivia
The effect of the Orb of Chance differs from its POE1 counterpart; instead, it is more similar to a Tainted Mythic Orb (or rather, a "non-Tainted" version of it).

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Fixed a bug that prevented Orbs of Chance being used on Life and Mana Flasks that had a non-boss drop Unique Flask on their base type.
}}
{{Version history table row|0.4.0c|
* Fixed a bug where Talismans were not Chanceable into their Unique equivalents.
}}
{{Version history table row|0.3.0|
* Orb of Chance has received new 3D art.
* Orbs of Chance are now more likely to succeed on Amulets, Rings, Belts and Charms.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Sister|poewiki}}
