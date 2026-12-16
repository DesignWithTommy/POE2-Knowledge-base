# Persistent Ground I
source: https://www.poe2wiki.net/wiki/Persistent_Ground_I
last_edit: 2026-12-09T14:46:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Persistent Ground I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDomain
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportPersistentGroundPlayer
|support_gem_category                    = Persistent Ground
|gem_description                         = Supports Skills which create Ground Surfaces, causing created Surfaces to last much longer.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = ground_effect_duration_+%
|static_stat1_value                      = 50
|stat_text                               = 50% increased duration of Ground Surfaces created by Supported Skills
|level1                                  = 1
|release_version                         = 0.2.0
}}

Persistent Ground I is a support gem.

__TOC__

## Skill functions and interactions
Ground effect created by the support skill cannot be destroyed before its duration expires. This disables effects that can destroy the ground effect prematurely, such as detonating a poison cloud created with Gas Grenade.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Is now a Tier 3 Support (previously Tier 2).
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* A number of Support Gems with simple effects have been renamed with names that more obviously hint at their functionality.
* "Domain" renamed to "Persistent Ground I"
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
