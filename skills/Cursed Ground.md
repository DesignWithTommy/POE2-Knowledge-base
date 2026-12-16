# Cursed Ground
source: https://www.poe2wiki.net/wiki/Cursed_Ground
last_edit: 2026-11-01T06:33:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Curse support gems, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Cursed Ground
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCursedGround
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Curse
|gem_tier                                = 3
|skill_id                                = SupportCursedGroundPlayer
|support_gem_category                    = Cursed Ground
|gem_description                         = Supports Curse Skills. Supported Curse Skills create areas which Curse Enemies so long as they are within them.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = curse_apply_as_curse_zone
|static_stat1_value                      = 1
|static_stat2_id                         = maximum_curse_zones_allowed
|static_stat2_value                      = 2
|stat_text                               = Supported Skills create Cursed Ground
Enemies on the Cursed Ground from a Supported Skill are Cursed while within it
Limit 2 areas of Cursed Ground
|level1                                  = 1
|release_version                         = 0.1.0
}}

Cursed Ground is a support gem. It supports curse skills causing them to curse monsters in a set area rather than curse the monsters directly.

__TOC__

## Skill functions and interactions
If a curse is supported by both Cursed Ground and Hex Bloom, the cursed ground behavior will override the hex bloom and the curse will not transfer to other monsters upon death of a cursed monster.

Although the cursed ground itself has a duration, it does not count as the curse's duration, so it cannot be detonated by Hexblast.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Added "Curse" gem tag. {{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
