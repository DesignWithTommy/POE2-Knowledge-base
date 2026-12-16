# Ryslatha's Coil
source: https://www.poe2wiki.net/wiki/Ryslatha%27s_Coil
last_edit: 2026-12-11T22:34:41Z
categories: Derived items, Unique belts, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Ryslatha's Coil
|class_id                                = Belt
|base_item                               = Ornate Belt
|explicit1                               = +(80-100) to maximum Life
|explicit2                               = (30-50)% increased Flask Life Recovery rate
|explicit3                               = (30-40)% more maximum Physical Attack Damage
|explicit4                               = (40-30)% less minimum Physical Attack Damage
|flavour_text                            = All creatures have the potential for greatness or unequivocal failure.
|release_version                         = 0.1.0
}}

Ryslatha's Coil is a unique Ornate Belt.

## Mechanics
#% more maximum Physical Attack Damage and #% less minimum Physical Attack Damage are not actually "attack damage" modifiers. Instead, they modify the minimum and maximum range of the sum of physical damage after conversion. For example, an attack with a damage range of 10-40 physical damage would be treated as having a range of 7-56 physical damage instead. This is notably useful for ailments like Bleeding which cares about the highest damage dealt in a hit, rather than an average.

These modifiers apply after conversion; the modified range only applies to the damage range of physical damage. If physical damage is converted to another damage type, it no longer benefits from these stats. However, if another damage type is converted to physical damage, it does benefit from these stats.

{{Item acquisition}}

## Legacy variants
Ryslatha's Coil has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|1.0.0
|implicit=
* Has (1-3) Charm Slots
* (10-15)% reduced Charm Charges Used
|explicit=
* +(80-100) to maximum Life
* (30-50)% increased Flask Life Recovery rate
* (30-40)% more maximum Physical Attack Damage
* (30-40)% less minimum Physical Attack Damage
}}
{{legacy variant table row|0.2.0f
|implicit=
* Charm Slots: 1
* (10-15)% reduced Charm Charges Used
|explicit=
* +(80-100) to maximum Life
* (30-50)% increased Flask Life Recovery rate
* (30-40)% more maximum Physical Attack Damage
* (30-40)% less minimum Physical Attack Damage
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Implicit Modifiers on Belts now grant +1-2 Charm Slots (previously +1-3).
* Now has 30% Less Minimum Physical Attack Damage (previously 30-40%). Existing items can be updated using a Divine Orb, if you really felt like it.
}}
{{Version history table row|0.2.0f|
* Belts level 30 and above now have implicit modifiers with 1-2 Charm Slots, while Belts level 60 and above now have implicit modifiers with 1-3 Charm Slots. This only affects new Belts found after this patch has been deployed.
}}
{{Version history table row|0.2.0|
* Fixed a bug where sources of less minimum or more maximum Physical Attack Damage, such as Heft Support or the Ryslatha's Coil Unique Belt, were not working correctly with damage conversion.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{sister|poewiki}}
