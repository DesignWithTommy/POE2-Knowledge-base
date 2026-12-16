# Rip
source: https://www.poe2wiki.net/wiki/Rip
last_edit: 2026-12-09T14:56:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Duration support gems, Melee support gems, Physical support gems, Remnant support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Rip
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemRip
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, Melee, Physical, Duration, Remnant
|gem_tier                                = 3
|skill_id                                = SupportRipPlayer
|support_gem_category                    = Rip
|gem_description                         = Supports Melee Attack Skills you use or Trigger yourself. Killing Blows with Supported Skills on Bleeding enemies create a Blood Remnant. Blood Remnants increase your Life regeneration rate for a short while after being collected.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_remnant_duration_ms
|static_stat1_value                      = 8000
|static_stat2_id                         = create_life_remnant_on_melee_kill_bleeding_enemy_%
|static_stat2_value                      = 100
|static_stat3_id                         = rip_support_life_regeneration_rate_+%
|static_stat3_value                      = 10
|static_stat4_id                         = rip_support_buff_base_duration
|static_stat4_value                      = 5000
|static_stat5_id                         = rip_support_life_remnant_creation_radius
|static_stat5_value                      = 15
|stat_text                               = Remnants created by Supported Skills last for 8 seconds
Supported Skills create a Blood Remnant when dealing a killing blow to a Bleeding Enemy
Remnants created this way increase Life regeneration rate by 10% for 5 seconds when collected, up to a maximum of 100%
Remnants are created within a 1.5 metre radius of the slain Enemy
|level1                                  = 1
|release_version                         = 0.2.0
}}

Rip is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Remnants created this way increased Life Regeneration rate by 10% for 8 seconds when collected, up to a maximum of 100% (previously 5 seconds).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
