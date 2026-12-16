# Morior Invictus
source: https://www.poe2wiki.net/wiki/Morior_Invictus
last_edit: 2026-02-01T11:36:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Items with improper modifiers, Unique body armours, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Morior Invictus
|class_id                                = Body Armour
|base_item                               = Grand Regalia
|explicit1                               = (300-400)% increased Armour, Evasion and Energy Shield
|explicit2_text                               = Has 4 Augment Sockets (Hidden)
|explicit3_text                               = 
|explicit3_random_list                   = {{Item random list mods|where=mods.domain=1 AND mods.generation_type=3 AND mods.mod_groups HOLDS "SoulCore"
  AND mods.id LIKE "%Unique%PerSocketable%"
  AND mods.id NOT LIKE "%UniqueMaximumLifePerSocketable%"
  AND mods.id NOT LIKE "%UniqueMaximumManaPerSocketable%"
  AND mods.id NOT LIKE "%UniqueItemRarityPerSocketable%"
  AND mods.id NOT LIKE "%UniquePercentAllAttributesPerSocketable%"}}
|flavour_text                            = The Unblinking Eye did not cower and wail.
They stood against the end.
|drop_text                               = Drops from The Arbiter of Ash.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}

Morior Invictus is a unique Grand Regalia.

## Mechanics
This item always drops with 4 augment sockets. It cannot gain more from an Artificer's Orb, but it can gain a fifth socket by being corrupted. While unidentified, this item will always display as having an "Exceptional" Grand Regalia base type. However, it can also drop with quality over 20%, but not with an additional (e.g. 5 total) augment socket.

: This unique randomly generates with three of the following modifiers:

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.generation_type=3 AND mods.mod_groups HOLDS "SoulCore" 
AND mods.id LIKE "%Unique%PerSocketable%" 
AND mods.id NOT LIKE "%UniqueMaximumLifePerSocketable%"
AND mods.id NOT LIKE "%UniqueMaximumManaPerSocketable%"
AND mods.id NOT LIKE "%UniqueItemRarityPerSocketable%"
AND mods.id NOT LIKE "%UniquePercentAllAttributesPerSocketable%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

{{Item acquisition}}

## Legacy variants
Morior Invictus has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.4.0
|explicit=
* (200–300)% increased Armour, Evasion and Energy Shield
* 
** +(4–6) to all Attributes per Socket filled
** +(5–7)% to all Elemental Resistances per Socket filled
** +(25–40) to maximum Life per Socket filled
** +(20–30) to maximum Mana per Socket filled
** +(7–10)% to Chaos Resistance per Socket filled
** (6–10)% increased Global Defences per Socket filled
** (4–6) Life Regeneration per second per Socket filled
** Hits against you have (10–15)% reduced Critical Damage Bonus per Socket filled
** +(6–10) to Spirit per Socket filled
** +(40–60) to Stun Threshold per Socket filled
* Has 4 Augment Sockets (Hidden)
}}
{{legacy variant table row|0.2.0
|explicit=
* (200–300)% increased Armour, Evasion and Energy Shield
*  
** 10% increased Rarity of Items found per Socket Filled
** 5% increased Maximum Life per Socket Filled
** 5% increased Maximum Mana per Socket Filled
** 5% increased all Attributes per Socket Filled
** +10 to Spirit per Socket Filled
** 10% increased global Defences per Socket Filled
** +10% to all Elemental Resistances per Socket Filled
* Has 4 Augment Sockets (Hidden)
}}
{{Legacy variant table end}}

## Gallery
## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Morior Invictus now has "300-400% Increased Armour, Evasion and Energy Shield" (previously 200-300%).
* Morior Invictus now has "+10-14 to Spirit Per Socket Filled" (previously 6-10). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+8-10% to All Elemental Resistances Per Socket Filled" (previously 5-7). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+5-7 to All Attributes Per Socket Filled" (previously 4-6). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+45-60 to Maximum Life Per Socket Filled" (previously 25-40). Existing items can be updated using a Divine Orb.
* Morior Invictus now has ""+50-60 to Maximum Mana Per Socket Filled"" (previously 20-30). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+10-13% to Chaos Resistance Per Socket Filled" (previously 7-10%). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+9-12% Increased Global Defences Per Socket Filled" (previously 6-10%). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+8-12 Life Regeneration Per Second Per Socket Filled" (previously 4-6). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "Hits Against You Have 15-20% Reduced Critical Damage Bonus Per socket Filled" (previously 10-15). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+70-90 to Stun Threshold Per Socket Filled" (previously 40-60). Existing items can be updated using a Divine Orb.
}}
{{Version history table row|0.3.0|
* Morior Invictus now always counts as having an Exceptional base type. {{Undocumented}}
}}
{{Version history table row|0.2.0|
* The Morior Invictus Unique Body Amour now generates with 3 random modifiers (previously 2).
* The following random modifiers can no longer roll:
** 10% increased Rarity of Items found per Socketed Rune or Soul Core
** 5% increased Maximum Life per Socketed Rune or Soul Core
** 5% increased Maximum Mana per Socketed Rune or Soul Core
** 5% increased all Attributes per Socketed Rune or Soul Core
* The following random modifiers have been adjusted:
** +6-10 to Spirit per Socketed Rune or Soul Core (previously 10)
** 6-10% increased global Defences per Socketed Rune or Soul Core (previously 10)
** +5-7% to all Elemental Resistances per Socketed Rune or Soul Core (previously 10)
* Added 7 new random per Socketed Rune or Soul Core modifiers.{{efn|name=0.2.0}}
* The modifiers on Morior Invictus now state "per Socket filled" (from "per Socketed Rune or Soul Core"){{undocumented}}
* Fixed a bug where Spirit granted by the Morior Invictus Unique Body Armour was still granted when you could not gain Spirit from equipment.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Notes
{{Notelist|notes=
{{efn|name=0.2.0|The following modifiers were newly added:
* +(4–6) to all Attributes per Socket filled
* +(25–40) to maximum Life per Socket filled
* +(20–30) to maximum Mana per Socket filled
* +(7–10)% to Chaos Resistance per Socket filled
* (4–6) Life Regeneration per second per Socket filled
* Hits against you have (10–15)% reduced Critical Damage Bonus per Socket filled
* +(40–60) to Stun Threshold per Socket filled
}}
}}

{{Navbox Unique Items}}
