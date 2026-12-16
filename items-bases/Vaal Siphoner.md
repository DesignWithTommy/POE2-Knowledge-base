# Vaal Siphoner
source: https://www.poe2wiki.net/wiki/Vaal_Siphoner
last_edit: 2026-06-12T01:29:43Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Fate of the Vaal, Incubators

{{Item
|rarity_id                               = normal
|name                                    = Vaal Siphoner
|class_id                                = IncubatorStackable
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 1
|tags                                    = incursion_currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyIncursionVaalIncubator
|stack_size                              = 10
|description                             = Adds a kill threshold to a Corrupted Rare Jewellery item, when threshold is met
Siphons a random modifier and improves the numeric values of other modifiers
|help_text                               = Right click this item then left click on a corrupted rare jewellery item to apply it.
|stack_size_currency_tab                 = 5000
|drop_text                               = Can drop from Royal Trove in Atziri's Temple after defeating Atziri, the Red Queen. Can also drop from Ancient Beacon chests.
|is_drop_restricted                      = true
|release_version                         = 0.4.0
}}
{{Keyword infobox|VaalSiphoner}}

Vaal Siphoner is an incubator item that can be used on a corrupted rare jewellery item.

## Mechanics
While accumulating kills, the item will have an additional temporary line on the item: {{c|corrupted|Bathing in Blood}}, and displays the minimum monster level and number of kills required to activate the item's effect. Vaal Siphoners can be used repeatedly on the same item, though attempting to use a Vaal Siphoner on an item currently accumulating kills will overwrite it.

After killing a specified number of enemies once a Vaal Siphoner is applied, a random explicit modifier is siphoned (loses a tier, if possible) and all other explicit modifiers will be improved, having each of their values randomised between their current value and 110% of their maximum value (e.g. a modifier originally at 33% of its range will reroll a random value between 33-110% of its range). This randomisation occurs independently for each modifier. The numeric value of the modifier will never exceed 110% of its maximum value. The improved modifiers still retain their original tiers. The siphoned modifier will never be removed even if it is already at the lowest tier; the improving still occurs if no modifiers can lose a tier.

As this item can only be used on corrupted rings and amulets, it is mutually exclusive with Omen of Sanctification's numeric value randomisation.

As an item, it is somewhat similar to Path of Exile's incubators.

{{item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Fate of the Vaal}}
{{Navbox Items}}
