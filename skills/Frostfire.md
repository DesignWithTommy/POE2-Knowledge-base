# Frostfire
source: https://www.poe2wiki.net/wiki/Frostfire
last_edit: 2026-12-09T14:38:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Cold support gems, Fire support gems, Intelligence support gems, Payoff support gems

{{Item
|rarity_id                               = normal
|name                                    = Frostfire
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemFrostfire
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Cold, Fire, Payoff
|gem_tier                                = 3
|skill_id                                = SupportFrostfirePlayer
|support_gem_category                    = Frostfire
|gem_description                         = Supports any skill that Hits enemies, causing it to Consume Freeze on Igniting a Frozen enemy to boost the effect of the Ignite.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = ignite_effect_+%_final_against_frozen_enemies
|static_stat1_value                      = 50
|static_stat2_id                         = never_freeze
|static_stat2_value                      = 1
|static_stat3_id                         = remove_freeze_on_ignite
|static_stat3_value                      = 1
|static_stat4_id                         = support_frostfire_ignite_effect_+%_final_vs_frozen_unique_enemies
|static_stat4_value                      = 25
|stat_text                               = 50% more Magnitude of Ignite inflicted on Frozen targets with Supported Skills
Supported Skills cannot cause Freeze buildup
Supported Skills Consume Freeze from Enemies they Ignite
25% more Magnitude of Ignite inflicted on Frozen Unique enemies with Supported Skills
|level1                                  = 1
|release_version                         = 0.1.0
}}

Frostfire is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now consumes all Freeze consumptions on the enemy to deal 25% more Ignite Damage, plus 25% more Ignite Damage per Freeze consumption consumed.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
