# Sunsplinter
source: https://www.poe2wiki.net/wiki/Sunsplinter
last_edit: 2026-12-11T22:46:52Z
categories: Pages with broken item links, Pages with script errors, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Sunsplinter
|class_id                                = Buckler
|base_item                               = Array Buckler
|inherent_skill1_id                      = ParryPlayer
|inherent_skill1_min_level               = 0
|inherent_skill1_max_level               = 0
|explicit1                               = (100-300)% increased Evasion Rating
|explicit2_text                               = +(1-2) to Level of all Fire Skills
+(1-2) to Level of all Cold Skills
+(1-2) to Level of all Lightning Skills
+(1-3)% to Maximum Fire Resistance
+(1-3)% to Maximum Cold Resistance
+(1-3)% to Maximum Lightning Resistance
|explicit2_random_list                   = {{Item random list mods|where=mods.domain=1 AND mods.generation_type=3 AND (mods.id LIKE "%UniqueMaximumElementalResistances%" OR mods.id LIKE "%UniqueAdditionalElementalGemLevels%")}}
|flavour_text                            = "Lundara held back the hordes, while Solerai rose to split the sky.
With a single stroke, she ended the Winter of the World."
- Wranga, tale-woman of the Wahida akhara
|release_version                         = 0.2.0
}}

Sunsplinter is a unique Array Buckler.

## Mechanics
The maximum resistance and level of skills modifiers are each a single modifier that can roll specific combinations of values (i.e. +1 Fire skills, +2 Cold skllls, +1 Lightning skills).

* For max resistances, each damage type will randomly roll one of +1, +2, or +3 with no repeats.
* For level of skills, each damage type will randomly roll one of +1, +1, or +2.

The numeric values cannot be rerolled with a Divine Orb. The evasion modifier can be rerolled, however. This results in a total of 18 distinct variants. 

{{Item acquisition}}

## Gallery
File:Sunsplinter3D.png

## Legacy variants
Sunsplinter has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|1.0.0|
|implicit=
* Grants Skill: Parry
|explicit=
* (100-300)% increased Evasion Rating
* +(1-3) to Level of all Fire Skills
* +(1-3) to Level of all Cold Skills
* +(1-3) to Level of all Lightning Skills
* +(1-3)% to Maximum Fire Resistance
* +(1-3)% to Maximum Cold Resistance
* +(1-3)% to Maximum Lightning Resistance
}}
{{Legacy variant table end}}

For legacy variants of Sunsplinter, for each of the maximum resistances and level of skills modifiers, each of elemental damage types (fire, cold, lightning) will generate with either +1, +2, or +3 with no repeats (i.e. +2 Fire skills, +3 Cold skllls, +1 Lightning skills). This number is the minimum and maximum range for that modifier; the numeric values cannot be rerolled with a Divine Orb. The evasion modifier can be rerolled, however. This results in a total of 36 distinct variants. 

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants +2/+1/+1 to Fire/Cold/Lightning skills at random (previously +3/+2/+1).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
