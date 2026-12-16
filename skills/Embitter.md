# Embitter
source: https://www.poe2wiki.net/wiki/Embitter
last_edit: 2026-12-09T14:32:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Cold support gems, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Embitter
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemEmbitter
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Cold
|gem_tier                                = 2
|skill_id                                = SupportEmbitterPlayer
|support_gem_category                    = Embitter
|gem_description                         = Supports Skills which can Damage Enemies with Hits, causing all sources of Damage Gained to instead be treated as Damage Gained as extra Cold for Supported Skills.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = all_damage_gained_as_cold_instead
|static_stat1_value                      = 1
|stat_text                               = If Supported Skills would gain extra Damage of any Type other than Cold, they gain extra Cold Damage instead
|level1                                  = 1
|release_version                         = 0.2.0
}}

Embitter is a support gem.

__TOC__

## Skill functions and interactions
To understand how Embitter precisely works, it is important to understand how damage is calculated, and the order of operations to calculate it.

Embitter is active during 3.2 Damage conversion (both at step 1 and step 2), but has no effect on 3.1 Flat damage calculation. This has been tested and confirmed in PoE2 v0.5.

In practice, this means: 

* Embitter does NOT affect added flat damage, such as # to # Added Fire Damage from Flame Wall or rings

* Embitter affects Skill-based damage gain, such as Gain #% of damage as damage of the corresponding Type from Eye of Winter or Twister

* Embitter affects Global damage gain, such as Gain #% of damage as Extra Lightning Damage from items, buffs, support gems, or passive skills

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has a Cost Multiplier of 100% (previously 120%).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
