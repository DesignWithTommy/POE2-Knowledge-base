# Immaculate Adherence
source: https://www.poe2wiki.net/wiki/Immaculate_Adherence
last_edit: 2026-12-11T21:05:56Z
categories: Derived items, Expedition, Unique amulets, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Immaculate Adherence
|class_id                                = Amulet
|base_item                               = Solar Amulet
|explicit1                               = 100% of Damage is taken from Mana before Life
|explicit2                               = Cannot have Energy Shield
|explicit3                               = Convert 100% of maximum Energy Shield to maximum Divinity
|explicit4                               = (0-100)% increased maximum Divinity
|explicit5                               = 20% reduced maximum Divinity per Corrupted Item Equipped
|explicit6                               = Skills Cost Divinity instead of Mana or Life
|flavour_text                            = To stray is to condemn this world to sin.
|drop_text                               = Drops from The Arbiter of Divinity.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Immaculate Adherence is a unique Solar Amulet.

## Mechanics
Divinity is a resource similar to mana that can be spent for skills. Divinity regenerates at a rate of 8% per second, which has no way to be scaled.

Modifiers to both Life and Mana Cost efficiency will also apply to Divinity cost. This allows skills to be affected by cost efficiency modifiers for resources it normally does not use, such as life cost efficiency affecting a skill that only spends mana.

{{psl|Eldritch Battery}}'s Mana Costs are Doubled does not affect Divinity cost, and the energy shield to mana conversion from Eldritch Battery takes priority over Immaculate Adherence's Cannot have Energy Shield modifier. It will split the energy shield conversion in half between Divinity and mana, unless the conversion modifier's ratio is altered through corruption.

Skills costs which have been paid with Divinity do not count as having been paid with Life and/or Mana. Skills which check for paid life and/or mana costs, such as {{sl|Mana Tempest}} and {{sl|Sigil of Power}}, will ignore Divinity costs.

Divinity is not used for other effects that sacrifice or consume life or mana (i.e. not spent as a cost), such as Mana Flare.

{{Item acquisition}}

## Legacy variants
Immaculate Adherence has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|1.0.0|
|implicit=
* +(10-15) to Spirit
|explicit=
* 100% of Damage is taken from Mana before Life
* Cannot have Energy Shield
* Convert 100% of maximum Energy Shield to maximum Divinity
* (0-100)% increased maximum Divinity
* 20% reduced maximum Divinity per Corrupted Item Equipped
* Skills Cost Divinity instead of Mana or Life
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Divinity Regeneration rate is now 8% of Base Divinity (previously 25%), and now grants 50% reduced maximum Divinity per Corrupted Item Equipped (previously 20%).
}}
{{Version history table row|0.5.1|
* Skills that are unusuable because you don't have enough Divinity are now greyed out correctly.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{Navbox Expedition}}
