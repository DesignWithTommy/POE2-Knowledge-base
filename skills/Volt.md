# Volt
source: https://www.poe2wiki.net/wiki/Volt
last_edit: 2026-12-09T15:07:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Dexterity support gems, Lightning support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Volt
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemVolt
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Projectile, Lightning
|gem_tier                                = 2
|skill_id                                = SupportVoltPlayer
|support_gem_category                    = Volt
|gem_description                         = Supports Projectile Attack Skills you use yourself. Supported Skills gain Voltaic Charge as you move, up to a maximum. When used, Supported Skills expend that Charge to gain extra Lightning Damage.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_static_charge_charge_gain_per_metre
|static_stat1_value                      = 2
|static_stat2_id                         = support_static_charge_maximum_charge
|static_stat2_value                      = 30
|static_stat3_id                         = support_static_charge_%_damage_gained_as_lightning_per_10_charge
|static_stat3_value                      = 10
|stat_text                               = Supported Skills gain 2 Voltaic Charge per Metre travelled
Supported Skills have 30 maximum Voltaic Charge
Supported Skills consume all Voltaic Charge on use
Supported Skills gain 1% of Damage as extra Lightning Damage per Voltaic Charge consumed
|level1                                  = 1
|release_version                         = 0.2.0
}}

Volt is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants 4 Voltaic Charge per meter Travelled up to a maximum of 40 (previously 2, up to a maximum of 30), and now additionally grants 1 Chain per 40 Voltaic Charge.
}}
{{Version history table row|0.5.0|
* Volt: Now grants Supported Skills gain 2 Voltaic Charge per metre travelled (previously 3). Supported Skills now also Gain 1% of Damage as extra Lightning Damage per Voltaic Charge consumed (previously 5% per ten Voltaic Charge).
* Fixed an issue where Volt Support incorrectly had the Chaining tag.
}}
{{Version history table row|0.3.0|
* No longer has "Supported Skills Chain 1 time per ten Voltaic Charge consumed".{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
