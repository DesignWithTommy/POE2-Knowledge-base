# Omen of Homogenising Exaltation
source: https://www.poe2wiki.net/wiki/Omen_of_Homogenising_Exaltation
last_edit: 2025-12-10T08:54:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Omens

{{Item
|rarity_id                               = normal
|name                                    = Omen of Homogenising Exaltation
|class_id                                = Omen
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 75
|tags                                    = default
|metadata_id                             = Metadata/Items/Currency/OmenOnExaltAddExistingModType
|stack_size                              = 10
|description                             = While this item is active in your inventory your next
Exalted Orb will add a Modifier of the same
type as an existing Modifier on the Item
|help_text                               = Right click this item in your inventory to set it to be active. This item is consumed when triggered.
|stack_size_currency_tab                 = 5000
|drop_enabled                            = false
|is_drop_restricted                      = true
|release_version                         = 0.3.0
|removal_version                         = 0.4.0
}}

Omen of Homogenising Exaltation is an Omen item.

## Mechanics
This omen will cause your next Exalted Orb to add a modifier matching any one of the tags on the item's current modifiers. It will fail if there are no eligible mods with a matching tag.

If used with Omen of Greater Exaltation, both modifiers will match a tag on existing modifiers independently. The added modifiers' tags do not influence each other. It will fail if two modifiers with matching tags cannot be added. 

If there are no tags on the item's current modifiers, it will consume the Omen on use and add a random modifier.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Omen of Homogenising Exaltation and the Omen of Homogenising Coronation have been disabled from dropping. Existing items are still functional.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Ritual|nocat=1}}
{{Navbox Items}}
