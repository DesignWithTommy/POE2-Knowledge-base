# Cursecarver
source: https://www.poe2wiki.net/wiki/Cursecarver
last_edit: 2026-10-08T10:27:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique wands

{{Item
|rarity_id                               = unique
|name                                    = Cursecarver
|class_id                                = Wand
|base_item                               = Acrid Wand
|drop_level                              = 33
|required_level                          = 33
|required_intelligence                       = 60
|inherent_skill1_id                      = CorpseCloudPlayer
|inherent_skill1_min_level               = 9
|explicit1                               = (80-100)% increased Spell Damage
|explicit2                               = (10-20)% increased Cast Speed
|explicit3                               = Lose 10 Life per enemy killed
|explicit4                               = (30-50)% increased Mana Regeneration Rate
|explicit5_text                               = +4 to Level of  Skills
|explicit5_random_list                   = {{Item random list mods|where=mods.generation_type=3 AND mods.mod_groups HOLDS "CurseCastBonus" AND NOT (mods.id LIKE "UniqueFlammabilityGemLevel%" OR mods.id LIKE "UniqueHypothermiaGemLevel%" OR mods.id LIKE "UniqueConductivityGemLevel%")}}
|flavour_text                            = Lost in the Black Fen, Erian hoped that dawn would save him. He had no idea how far away the light truly was.
|release_version                         = 0.2.0
}}

Cursecarver is a unique Acrid Wand. The required level and attributes depend on the level of granted skill.

## Mechanics
+4 to Level of  Skills: This modifier can roll a random curse skill:

* Elemental Weakness
* Vulnerability
* Despair
* Enfeeble
* Temporal Chains

{{Item acquisition}}

## Gallery
## Version history
{{Version history table header}}
{{Version history table row|0.5.4b|
* Fixed a bug where Cursecarver was unable to generate with Vulnerability as its chosen curse (those cases instead picked Elemental Weakness, leading to higher rates of that option). This does not change existing items.
}}
{{Version history table row|0.3.0|
* Items with inherent Skills can now rarely drop with Skill levels up to level 20 in high-tier Maps.
* As the curses Flammability, Hypothermia, and Conductivity were combined into Elemental Weakness in version 0.3.0, these three curses can no longer roll, and existing Cursecarvers with modifiers to these curses were changed to affect Elemental Weakness instead.{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{sister|poewiki}}
