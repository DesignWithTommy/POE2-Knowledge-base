# Infernal Legion II
source: https://www.poe2wiki.net/wiki/Infernal_Legion_II
last_edit: 2026-10-08T14:29:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Minion support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Infernal Legion II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemInfernalLegionTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Minion, AoE, Fire
|gem_tier                                = 5
|skill_id                                = SupportInfernalLegionPlayerTwo
|support_gem_category                    = Infernal Legion
|gem_description                         = Supports skills which create Minions which can be damaged, causing them and enemies near them to Ignite. The damage of the Ignite is based on the Life of the supported Minion.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = minion_fire_damage_%_of_maximum_life_taken_per_minute
|static_stat1_value                      = 600
|static_stat2_id                         = minion_fire_damage_resistance_%
|static_stat2_value                      = 20
|static_stat3_id                         = support_minions_ignite_for_%_max_life
|static_stat3_value                      = 10
|static_stat4_id                         = infernal_legion_minion_burning_effect_radius
|static_stat4_value                      = 20
|stat_text                               = Minions from Supported Skills take 10% of their maximum Life as Fire Damage per second
Minions from Supported Skills have +20% to Fire Resistance
Minions from Supported Skills Ignite Enemies within a radius of 2 metres as though dealing Base Fire Damage equal to 10% of Minion's Maximum Life
|level1                                  = 1
|inventory_icon                          = Infernal Legion I
|release_version                         = 0.3.0
}}

Infernal Legion II is a support gem.

__TOC__

## Skill functions and interactions
The ignite debuff does not stack; enemies will only take damage from the highest ignite if in range of multiple Infernal Legion minions.

As Infernal Legion II grants additional fire resistance to supported minions, it causes them to take less damage from the degeneration, which can be detrimental if the goal is to kill the minion (e.g. for Cast on Minion Death) or bring the minion to low life. In this case, using Infernal Legion I is more efficient.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Now grants Minions from Supported Skills take 10% of their maximum Life as Fire Damage per second (previously 20%), and Minions from Supported Skills Ignite Enemies within a radius of 2 metres as though dealing Base Fire Damage equal to 10% of Minion's Maximum Life (previously 20%). Now additionally grants Minions from Supported Skills have +20% to Fire Resistance.
* Fixed a bug where the calculation for Infernal Legion was always a critical hit if it had any amount of critical hit chance.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Infernal Legion Support}}
