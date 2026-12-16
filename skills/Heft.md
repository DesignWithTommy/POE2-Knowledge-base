# Heft
source: https://www.poe2wiki.net/wiki/Heft
last_edit: 2026-06-01T17:40:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Physical support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Heft
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemHeft
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Physical
|gem_tier                                = 5
|skill_id                                = SupportHeftPlayer
|support_gem_category                    = Heft
|gem_description                         = Supports Skills which deal Damage, increasing the maximum Physical Damage of their Hits.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_heft_maximum_physical_damage_+%_final
|static_stat1_value                      = 30
|stat_text                               = Supported Skills deal 30% more Maximum Physical Hit Damage
|level1                                  = 1
|release_version                         = 0.1.0
}}

Heft is a support gem.

__TOC__

## Skill functions and interactions
#% more maximum Physical Hit Damage modifies the maximum range of the sum of physical damage after conversion. For example, a skill with a damage range of 10-40 physical damage would be treated as having a range of 10-52 physical damage instead. This is notably useful for ailments like Bleeding which cares about the highest damage dealt in a hit, rather than an average.

This modifier applies after conversion; the modified range only applies to the damage range of physical damage. If physical damage is converted to another damage type, it no longer benefits from this stat. However, if another damage type is converted to physical damage, it does benefit from this stat.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Added "Physical" gem tag.{{undocumented}}
* Fixed a bug where sources of less minimum or more maximum Physical Attack Damage, such as Heft Support or the Ryslatha's Coil Unique Belt, were not working correctly with damage conversion.
* Fixed a bug where Heft Support was only applying to attack skills.{{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
