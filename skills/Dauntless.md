# Dauntless
source: https://www.poe2wiki.net/wiki/Dauntless
last_edit: 2026-12-09T22:08:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Conditional support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Dauntless
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDauntless
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Conditional
|gem_tier                                = 0
|skill_id                                = SupportDauntlessPlayer
|support_gem_category                    = Dauntless
|gem_description                         = Supports Skills you use yourself which can cause Damaging Hits. Supported Skills cannot be used unless you have been stationary for a certain duration, but deal increasingly more damage the longer you are stationary. Cannot support Skills which have a cooldown or another usage Condition.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_cannot_be_used_unless_stationary_for_X_ms
|static_stat1_value                      = 1500
|static_stat2_id                         = support_unmoving_damage_+%_final_per_250_ms_stationary
|static_stat2_value                      = 3
|static_stat3_id                         = support_unmoving_damage_multiplier_cap
|static_stat3_value                      = 45
|stat_text                               = Supported Skills cannot be used unless you have been stationary for 1.5 seconds
This timer resets when you move
Supported Skills deal 3% more Damage with Hits for each quarter second you have been stationary, up to 45%
This Damage bonus resets when you move
|level1                                  = 1
|drop_enabled                            = false
|drop_text                               = Can be only acquired in Early access standard league from other players.
|release_version                         = 0.2.0
|removal_version                         = 0.3.0
}}

Dauntless is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}
Can be only acquired in Early access standard league from other players.

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Dauntless can't be engraved. {{undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
