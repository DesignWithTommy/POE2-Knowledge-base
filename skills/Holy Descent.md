# Holy Descent
source: https://www.poe2wiki.net/wiki/Holy_Descent
last_edit: 2026-12-09T14:39:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Duration support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Holy Descent
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemHolyDescent
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, AoE, Duration
|gem_tier                                = 5
|skill_id                                = SupportHolyDescentPlayer
|support_gem_category                    = Holy Descent
|gem_description                         = Supports Skills that leap into the air, causing them to create Consecrated Ground when you land.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_holy_descent_consecrated_ground_on_landing
|static_stat1_value                      = 1
|static_stat2_id                         = support_holy_descent_consecrated_ground_base_duration_ms
|static_stat2_value                      = 4000
|static_stat3_id                         = support_holy_descent_consecrated_ground_on_landing_radius
|static_stat3_value                      = 22
|stat_text                               = Supported Skills create Consecrated Ground for 4 seconds on landing
Supported Skills create Consecrated Ground in an area of 2.2 metres
|level1                                  = 1
|release_version                         = 0.1.0
}}

Holy Descent is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Supported Skills create Consecrated Ground for 8 seconds on landing (previously 4).
}}
{{Version history table row|0.2.0|
* Added "AoE" and "Duration" gem tags.{{undocumented}}
* Fixed a bug where the Holy Descent and Shocking Leap Support Gems would not enable area, duration or ground effect-related support gems to support their skill.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
