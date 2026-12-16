# Stomping Ground
source: https://www.poe2wiki.net/wiki/Stomping_Ground
last_edit: 2026-12-10T00:37:49Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Strength support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Stomping Ground
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemStompingGround
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Trigger
|gem_tier                                = 1
|skill_id                                = SupportStompingGroundPlayer
|additional_skill_ids                    = StompingGroundShockwavePlayer
|support_gem_category                    = Stomping Ground
|gem_description                         = Supports Travel skills, causing your footsteps to crack the earth and emit damaging shockwaves while using the skill.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_stomping_ground
|static_stat1_value                      = 1
|stat_text                               = {{c|gem|Support}}
Triggers a Shockwave when you take a step while using Supported Skills

{{c|gem|Shockwave}}
Attack Damage of this skill is 50% of Default Attack Damage
Shockwave radius is 2 metres
|level1                                  = True
|release_version                         = 0.1.0
}}

Stomping Ground is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Triggered Shockwaves no longer have Attack Damage of this skill is 50% of Default Attack Damage.
* It now instead scales with the level of the parent gem, dealing Weapon Damage of 50-156% at levels  1-20.
}}
{{Version history table row|1.0.0|rel=before|
* Fixed a bug where Shockwave damage could not be scaled.
}}
{{Version history table row|0.3.0|
* Shockwave no longer have Critical Hit Chance. {{undocumented}}
* Shockwave no longer have "Deals 100% to 150% of your Strength as Physical Damage". {{undocumented}}
* Shockwave now have "Attack Damage of this skill is 50% of Default Attack Damage". {{undocumented}}
}}
{{Version history table row|0.2.0|
* Stomping Ground's triggered Shockwaves now have a base Critical Hit Chance of 5%.
* The Stomping Ground Support's Shockwave now deals 100% to 150% of your Strength as Physical Damage (from 80 to 120%). {{undocumented}}
* The Stomping Ground Support's Shockwave radius is now 2 meters (previously 1.8). {{undocumented}}
* Added "Trigger" gem tag. {{undocumented}}
}}
{{Version history table row|0.1.0e|
* The Stomping Ground Support's Shockwave now deals 80% to 120% of your Strength as Physical Damage (from 20 to 30%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
