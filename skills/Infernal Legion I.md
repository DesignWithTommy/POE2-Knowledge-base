# Infernal Legion I
source: https://www.poe2wiki.net/wiki/Infernal_Legion_I
last_edit: 2026-06-29T02:41:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Minion support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Infernal Legion I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemInfernalLegion
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Minion, AoE, Fire
|gem_tier                                = 2
|skill_id                                = SupportInfernalLegionPlayer
|support_gem_category                    = Infernal Legion
|gem_description                         = Supports skills which create Minions which can be damaged, causing them and enemies near them to Ignite. The damage of the Ignite is based on the Life of the supported Minion.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = minion_fire_damage_%_of_maximum_life_taken_per_minute
|static_stat1_value                      = 600
|static_stat2_id                         = support_minions_ignite_for_%_max_life
|static_stat2_value                      = 10
|static_stat3_id                         = infernal_legion_minion_burning_effect_radius
|static_stat3_value                      = 15
|stat_text                               = Minions from Supported Skills take 10% of their maximum Life as Fire Damage per second
Minions from Supported Skills Ignite Enemies within a radius of 1.5 metres as though dealing Base Fire Damage equal to 10% of Minion's Maximum Life
|level1                                  = 1
|release_version                         = 0.1.0
}}

Infernal Legion I is a support gem.

__TOC__

## Skill functions and interactions
The ignite debuff does not stack; enemies will only take damage from the highest ignite if in range of multiple Infernal Legion minions.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Now grants Minions from Supported Skills take 10% of their maximum Life as Fire Damage per second (previously 20%), and Minions from Supported Skills Ignite Enemies within a radius of 1.5 metres as though dealing Base Fire Damage equal to 10% of Minion's Maximum Life (previously 20%).
* Fixed a bug where the calculation for Infernal Legion was always a critical hit if it had any amount of critical hit chance.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Infernal Legion" renamed to "Infernal Legion I"
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Infernal Legion Support}}
