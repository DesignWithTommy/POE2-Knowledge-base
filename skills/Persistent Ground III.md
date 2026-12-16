# Persistent Ground III
source: https://www.poe2wiki.net/wiki/Persistent_Ground_III
last_edit: 2026-12-09T21:58:11Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Persistent Ground III
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDomainThree
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 5
|skill_id                                = SupportPersistentGroundPlayerThree
|support_gem_category                    = Persistent Ground
|gem_description                         = Supports Skills which create Ground Surfaces, causing created Surfaces to last much longer as well as lowering the Cooldown Recovery Speed of affected Enemies. Ground Surfaces from Supported Skills only end when their duration expires.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = ground_effect_duration_+%
|static_stat1_value                      = 50
|static_stat2_id                         = ground_effects_apply_cooldown_speed_+%_final
|static_stat2_value                      = -30
|static_stat3_id                         = ground_effects_cannot_trigger
|static_stat3_value                      = 1
|stat_text                               = 50% increased duration of Ground Surfaces created by Supported Skills
Ground Surfaces from Supported Skills apply Suppressive Ground
Suppressive Ground inflicts 30% less Cooldown Recovery Rate
Ground Surfaces created by Supported Skills cannot be destroyed except by expiring
|level1                                  = 1
|inventory_icon                          = Persistent Ground I
|release_version                         = 0.3.0
|drop_enabled                            = false
|removal_version                         = 1.0.0
}}

Persistent Ground III is a support gem.

__TOC__

## Skill functions and interactions
Ground effect created by the support skill cannot be destroyed before its duration expires. This disables effects that can destroy the ground effect prematurely, such as detonating a poison cloud created with Gas Grenade.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Can no longer be obtained.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
