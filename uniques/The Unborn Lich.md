# The Unborn Lich
source: https://www.poe2wiki.net/wiki/The_Unborn_Lich
last_edit: 2026-12-11T23:07:39Z
categories: Abyss, Derived items, Items with improper modifiers, Pages with broken skill links, Unique items with legacy variants, Unique staves

{{Item
|rarity_id                               = unique
|name                                    = The Unborn Lich
|class_id                                = Staff
|base_item                               = Ravenous Staff
|required_level                          = 65
|required_intelligence                   = 114
|inherent_skill1_id                      = FeastOfFleshPlayer
|inherent_skill1_min_level               = 18
|inherent_skill1_max_level               = 20
|explicit1                               = (60-80)% increased Desecrated Modifier magnitudes
|explicit2_text                               = 
|explicit3_text                               = 
|explicit4_text                               = 
|explicit5_text                               = 
|explicit6_text                               = 
|explicit6_random_list                   = {{Item random list mods|where=mods.domain=28 AND mods.generation_type=1 AND mods.id LIKE "%UniqueKulemak%" OR mods.id LIKE "%AbyssMod%Staff%"}}
|flavour_text                            = In ghastly pits beneath the world,
Kulemak grows countless new bodies,
each more powerful than the last.
Not all of his abominations survive.
|drop_text                               = Drops from Vessel of Kulemak.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}

The Unborn Lich is a unique Ravenous Staff. The required level and attributes depend on the level of granted skill.

## Mechanics
{{sl|Feast of Flesh}}: This skill consumes nearby corpses to grant a life and mana regeneration buff to the user for 3 seconds. Regen amount increases with number of corpses consumed.

The Unborn Lich can also grant up to one of the following skills if they are chosen as a custom desecrated modifier option:
* {{sl|id=HisFoulEmergencePlayer}} (Physical/Chaos version of {{sl|Comet}}, creates Withering Ground)
* {{sl|id=ScatteringCalamityPlayer}} (Lightning version of {{sl|Ember Fusillade}}, can chain)
* {{sl|id=VileDisruptionPlayer}} (Physical version of {{sl|Lightning Warp}}, inflicts {{stl|Impale}})
* {{sl|id=HisWinnowingFlamePlayer}} (Fire version of {{sl|Reap}}, consumes {{stl|Ignite}} to create pillars of flame)
* {{sl|id=GraveCommandPlayer}} (Undead version of {{sl|Tame Beast}})

### Desecrated modifiers
This item randomly rolls the following Desecrated modifiers:

* 1 custom Desecrated prefix, listed below
* 1 Lich's Descrated prefix (specifically "Amanamu's", "Ulaman's", or "Kurgal's" staf modifiers)
* 1 Lich's Descrated suffix (specifically "of Amanamu", "of Ulaman", or "of Kurgal" staff modifiers)
* 1 Lich's Descrated prefix or suffix (specifically "Amanamu's", "Ulaman's", or "Kurgal's", or "of Amanamu, "of Ulaman", or "of Kurgal" staff modifiers)

If the custom Desecrated prefix grants a skill, it will be moved from the list of explicit affixes on the item to the implicit modifier space.

{{Item acquisition}}

## Legacy variants
The Unborn Lich has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.4.0
|implicit=
* Grants Skill: Level (18-20) Feast of Flesh
|explicit=
* (60-80)% increased Desecrated Modifier magnitudes
* 
* 
* 
}}
{{Legacy variant table end}}

## List of custom desecrated modifiers
{| class="wikitable sortable"
|+ 
|-
! Affix !!  Desecrated modifier
|-
| Prefix || (80–120)% increased Chaos Damage
Enemies you Kill have a (5–10)% chance to Explode, dealing a quarter of their maximum Life as Chaos Damage
|-
| Prefix || (80–120)% increased Chaos Damage
Enemies you Curse have (-8–-5)% to Chaos Resistance
|-
| Prefix || (10–20)% increased Duration of Elemental Ailments on Enemies
(80–120)% increased Elemental Damage
|-
| Prefix || (80–120)% increased Spell Physical Damage
(20–30)% chance to inflict Bleeding on Hit
|-
| Prefix || +(40–60) to Spirit
(6–10)% increased Spirit Reservation Efficiency of Skills
|-
| Prefix || (13–31)% increased Magnitude of Unholy Might buffs you grant
You have Unholy Might
|-
| Prefix ||Grants Skill: {{sl|id=HisFoulEmergencePlayer}} 
|-
| Prefix ||Grants Skill: {{sl|id=ScatteringCalamityPlayer}} 
|-
| Prefix ||Grants Skill: {{sl|id=VileDisruptionPlayer}} 
|-
| Prefix ||Grants Skill: {{sl|id=HisWinnowingFlamePlayer}} 
|-
| Prefix ||Grants Skill: {{sl|id=GraveCommandPlayer}} 
|}

## List of Lich's desecrated prefix modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=28 AND mods.generation_type = 1 AND mods.id LIKE "%AbyssMod%Staff%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## List of Lich's desecrated suffix modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=28 AND mods.generation_type = 2 AND mods.id LIKE "%AbyssMod%Staff%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Gallery
## Trivia
The Unborn Lich is very similar to a Path of Exile unique, Cane of Kulemak.

There is a sixth granted skill called "His Dark Horizon" which was datamined but not enabled to roll. It is a cold version of Mana Tempest.

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Prefix Desecrated Modifier no longer grants 20-30% chance to inflict Bleeding on Hit now, instead now providing 40-50% increased Pin Buildup.
* The His Foul Emergence Skill no longer has +1 second to Total Cast Time. It now has 2.4 seconds Base Cast Time (previously 1 second).
* The His Grave Command Skill now causes the bound Undead Minion to gain more Damage per Undead Minion you control. Monsters bound to the created Soul Crystals now count as Undead Minions.
}}
{{Version history table row|0.5.0|
* The Skills granted by the Unborn Lich Unique Staff have received the following changes:
* {{sl|id=HisFoulEmergencePlayer}} now has a Mana Cost of 0 (previously 18-189 at gem levels 1-20) and a Cooldown Time of 8 seconds at all levels (previously 25-15.5 at Gem levels 1-20). Inflicted Wither now lasts 10 seconds (previously 8) and Withering Ground duration is now 8 seconds (previously 5).
* {{sl|id=ScatteringCalamityPlayer}} now has a Mana Cost of 0 (previously 3-37 at Gem levels 1-20). 
* {{sl|id=VileDisruptionPlayer}} now has a Mana Cost of 0 (previously 8-83 at Gem levels 1-20). Now has 100% increased Impale Magnitude at all levels (previously 2-40% at Gem levels 1-20), and now inflicts 2 impales at Gem level 20 and 3 impales at Gem level 25 (previously 1 at all levels).
* {{sl|id=HisWinnowingFlamePlayer}} now has a Cast Time of 0.7 seconds (previously 1 second) and has a Mana Cost of 0 (previously 6-68). Grisly Pyres triggered by Consuming Ignites now have a radius of 2 metres (previously 1.5 metres), deal 30% of the highest expected remaining Damage of the Consumed Ignites (previously 25%) and have a shorter delay before dealing its damage.
}}
{{Version history table row|0.4.0|
* The Unborn Lich now rolls 4 desecrated modifiers (previously 3).
* The Unborn Lich can now roll the granted skill His Grave Command.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Unique Items}}
{{sister|poewiki=Cane of Kulemak}}
