# Long Fuse I
source: https://www.poe2wiki.net/wiki/Long_Fuse_I
last_edit: 2026-12-09T14:43:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Long Fuse I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemLongFuse
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 4
|skill_id                                = SupportLongFusePlayer
|support_gem_category                    = Long Fuse
|gem_description                         = Supports Skills which have a Detonation Time, causing those Skills to have much higher Detonation Time and detonation damage.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_detonation_time_+%
|static_stat1_value                      = 50
|static_stat2_id                         = skill_grenade_detonate_only_at_end_of_duration
|static_stat2_value                      = 1
|static_stat3_id                         = support_long_fuse_detonation_damage_+%_final
|static_stat3_value                      = 30
|stat_text                               = Supported Skills have 50% increased Detonation Time
Grenades from Supported Skills cannot explode before the end of their Detonation Time
Detonations from supported Skills deal 30% more Damage
|level1                                  = 1
|release_version                         = 0.1.0
}}

Long Fuse I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has the condition that Grenades from Supported Skills cannot explode before the end of their Detonation Time.
* This means you can detonate them early for bonus damage.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Long Fuse" renamed to "Long Fuse I"
* Removed "Grenade" gem tag. {{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
