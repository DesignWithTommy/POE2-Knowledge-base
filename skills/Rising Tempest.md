# Rising Tempest
source: https://www.poe2wiki.net/wiki/Rising_Tempest
last_edit: 2026-12-09T14:56:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Rising Tempest
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemRisingTempest
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportTempestuousTempoPlayer
|support_gem_category                    = Rising Tempest
|gem_description                         = Supports Skills which deal Damage, raising Elemental Damage dealt for each Skill used Recently of a different Elemental type. Cannot support Minion Skills.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_elemental_damage_+%_final_per_different_elemental_skill_used_recently
|static_stat1_value                      = 12
|stat_text                               = Supported Skills deal 12% more Elemental Damage for each
Skill used Recently of a different Elemental type
|level1                                  = 1
|release_version                         = 0.1.0
}}

Rising Tempest is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now states Supported Skills deal 12% more Elemental Damage for each Elemental Type of Skills used in the past 8 seconds, rather than Supported Skills deal 12% more Elemental Damage for each Skill used Recently of a different Elemental type.
* The underlying functionality has not changed, but now tracks skill uses for twice as long.
}}
{{Version history table row|0.1.0e|
* Fixed a bug with the Rising Tempest Support where it was giving More Damage per Elemental Skill used rather than More Damage per Elemental Type that was used.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
