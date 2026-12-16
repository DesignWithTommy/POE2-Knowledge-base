# Fracturing Orb
source: https://www.poe2wiki.net/wiki/Fracturing_Orb
last_edit: 2026-12-15T23:37:15Z
categories: Base items, Currency items

{{Item
|rarity_id                               = normal
|name                                    = Fracturing Orb
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 1
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyFractureRare
|stack_size                              = 20
|description                             = Fracture a random modifier on a rare item with at least 4 Fracturable modifiers, 
locking it in place.
|help_text                               = Right click this item then left click a rare item to apply it. Cannot be used on Fractured items.
|stack_size_currency_tab                 = 5000
|drop_text                               = Drops from Cleansed monsters after Hidden Scars is allocated (Area Level 75+ required).
|is_drop_restricted                      = true
|release_version                         = 0.2.0
}}

Fracturing Orb is a currency item that lock a random modifier, preventing it from being removed or modified.

## Mechanics
Using a Fracturing Orb on an item will cause it to become a "fractured item". Fractured items can be modified with most currencies, but the fractured modifier cannot be removed or modified. The fractured modifier's numerical value cannot be randomised using a Divine Orb.

The target item must have at least 4 fracturable modifiers. For example, an item with 3 regular mods and one desecrated modifier (which can't be fractured) will not be valid for fracturing. It also cannot be used on unique items or items which already have fractured mods.

Fractured items are always at least magic rarity due to having an unremovable modifier. Fractured items cannot be upgraded to unique using an Orb of Chance.

{{Item acquisition}}

## Related Atlas passives
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.stat_text LIKE "%Fracturing Orb%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Fracturing Orbs can now only be used on a Rare item with at least 4 Fracturable Modifiers (previously 4 Modifiers).
}}
{{Version history table row|0.5.1|
* (Hotfix 2) Runeforging no longer un-Fractures mods.
* (Hotfix 8) Fractured modifiers can no longer be transformed by Fluxes nor the Passion of Aldur, Breath of Aldur, Ire of Aldur, and Betrayal of Aldur.
}}
{{Version history table row|0.5.0|
* Some items and content now require you to specialise in them through Atlas Passive Skills including Exceptional Items, Fracturing Orb, Irradiated Tablet and Overseer Tablet.
}}
{{Version history table row|0.2.0e|
*Fixed a bug where Divine Orbs were affecting Fractured Modifiers.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Sister|poewiki}}
