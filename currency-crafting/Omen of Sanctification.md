# Omen of Sanctification
source: https://www.poe2wiki.net/wiki/Omen_of_Sanctification
last_edit: 2026-12-15T23:43:37Z
categories: Base items, Omens

{{Item
|rarity_id                               = normal
|name                                    = Omen of Sanctification
|class_id                                = Omen
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 80
|tags                                    = default
|metadata_id                             = Metadata/Items/Currency/OmenOnDivineSanctify
|stack_size                              = 10
|description                             = While this item is active in your inventory your next
Divine Orb used on a Rare item will Sanctify it
|help_text                               = Right click this item in your inventory to set it to be active. This item is consumed when triggered.
|stack_size_currency_tab                 = 5000
|drop_text                               = Can appear as a reward in Ritual.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}

Omen of Sanctification is an Omen item.

## Mechanics
Using a Divine Orb on a {{c|rare|Rare}} item will apply a 0.78x to 1.22x multiplier (in increments of 0.01) to each modifier on the item independently (without rerolling their values) before rounding the values, then the item becomes Sanctified, preventing it from being modified any further.

It cannot be used on a corrupted item, and is therefore mutually exclusive with the similar corruption outcome and the effect of Vaal Siphoner that also modify the modifier's numeric value. Sanctification can be considered a more "predictable" variant of corruption.

Quality applies after the effect of sanctification as a separate step.

Rounding in the exact middle case (eg. for 1.5) chooses the value beneficial to the player (as opposed to rounding towards zero as is the norm).

##### An Example:
When you sanctify an amulet without quality and +3 to Level of all Spell Skills, the latter will change to:
* +3 if you roll 1.16 * 3 = 3.48
* +4 if you roll 1.17 * 3 = 3.51
If you would have used 50 % quality to caster modifiers prior to sanctifying, the Level of all Spell Skills would result in:
* +5 from 3 * 1.5 = 4.5 which is rounded down (since the default rule is that you round towards zero)
* +6 from 4 * 1.5 = 6

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.1|
* Sanctifying an item now multiplies the modifier values by 0.78x to 1.22x and rounds up the results, similar to unique item corruption. (from 0.8-1.2x).{{Undocumented}}
* (Hotfix 6) Omen of Sinistral Erasure, Omen of Dextral Erasure, Omen of Sinistral Annulment, Omen of Dextral Annulment, Omen of the Blessed and Omen of Sanctification can now generate in Rituals in level 79 and above instead of 80 and above.
}}
{{Version history table row|0.5.0|
* Sanctifying an item now multiplies each modifier value based on the current value, instead of randomising values.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Ritual|nocat=1}}
{{Navbox Items}}
