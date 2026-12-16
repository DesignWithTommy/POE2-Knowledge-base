# Derange
source: https://www.poe2wiki.net/wiki/Derange
last_edit: 2026-12-09T14:29:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Derange
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDerange
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support
|gem_tier                                = 4
|skill_id                                = SupportDerangePlayer
|support_gem_category                    = Derange
|gem_description                         = Supports Skills which you use yourself which can deal damage. Supported Skills gain an Energy Shield cost equal to your Intelligence, while also dealing more non-Ailment Damage over time based off of your Intelligence. Cannot support Channelling Skills.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = gain_energy_shield_cost_equal_to_intelligence
|static_stat1_value                      = 1
|static_stat2_id                         = support_shield_sacrifice_damage_over_time_+%_final_per_100_intelligence
|static_stat2_value                      = 8
|stat_text                               = Supported Skills gain an Energy Shield cost
equal to your Intelligence
Supported Skills deal 8% more
non-Ailment Damage over time per 100 Intelligence
|level1                                  = 1
|release_version                         = 0.2.0
}}

Derange is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has Supported Skills gain an Energy Shield cost equal to your Intelligence, or Supported Skills deal 8% more non-Ailment Damage over time per 100 Intelligence.
* It now has Supported Skills Gain 100% of Mana Cost as Extra Energy Shield Cost, and Supported Skills deal 30% more non-Ailment Damage over time.
* It can now also support Channelled Skills.
}}
{{Version history table row|0.5.0|
* Fixed a bug where Skills that cost a percentage of maximum Energy Shield could not be used if you had no maximum Energy Shield.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
