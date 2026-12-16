# Omen of Whittling
source: https://www.poe2wiki.net/wiki/Omen_of_Whittling
last_edit: 2026-06-07T23:28:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Omens

{{Item
|rarity_id                               = normal
|name                                    = Omen of Whittling
|class_id                                = Omen
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 75
|tags                                    = default
|metadata_id                             = Metadata/Items/Currency/OmenOnChaosLowestLevelMod
|stack_size                              = 10
|description                             = While this item is active in your inventory your next
Chaos Orb will remove the lowest level modifier
|help_text                               = Right click this item in your inventory to set it to be active. This item is consumed when triggered.
|stack_size_currency_tab                 = 5000
|drop_text                               = Can appear as a reward in Ritual.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}

Omen of Whittling is an Omen item.

## Mechanics
When used with a Chaos Orb, it will remove the modifier with the lowest item level requirement on an item and add a new modifier. Note that this is unrelated to the Tier of the modifier.

For example, if you have a quiver with the following modifiers:

* (T7) {{ml|AddedFireDamage3|display=verbose}} (ilvl 16)
* (T7) {{ml|IncreasedAccuracy3|display=verbose}} (ilvl 18)
* (T2) {{ml|AdditionalArrowChanceQuiver1|display=verbose}} (ivl 46)
* (T3) {{ml|IncreasedAttackSpeed2|display=verbose}} (ilvl 22)

The Fire damage modifier will always be removed. Item level requirements can be found on third party websites such as [https://www.craftofexile.com/?game=poe2 Craft of Exile] or [https://poe2db.tw/us/Modifiers PoE2DB].

After activating an Omen of Whittling, hovering over an item before applying a Chaos Orb to it will display the possible modifiers that can be removed.

It is possible for Omen of Whittling to remove an unrevealed desecrated modifier; it will always count as an ilvl 1 modifier.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.1|
* Omen of Whittling will now correctly highlight Desecrated modifiers if they can be rerolled.
}}
{{Version history table row|0.2.0g|
* Fixed a visual bug where crafting on a fractured item with an Omen of Whittling, an Omen of Sinistral Erasure, or an Omen of Dextral Erasure could highlight the wrong modifiers.
}}
{{Version history table row|0.1.1|
* After activating an Omen of Whittling, hovering over an item before applying a Chaos Orb to it will now display which modifier will be rerolled.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Ritual|nocat=1}}
{{Navbox Items}}
