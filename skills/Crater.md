# Crater
source: https://www.poe2wiki.net/wiki/Crater
last_edit: 2026-12-09T16:12:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Duration support gems, Fire support gems, Melee support gems, Strength support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Crater
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCrater
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Melee, Trigger, Fire, Duration
|gem_tier                                = 2
|skill_id                                = SupportCraterPlayer
|additional_skill_ids                    = TriggeredCraterPlayer
|support_gem_category                    = Crater
|gem_description                         = Supports Melee Skills that leap into the air, causing them to create Fissures when you land. Cannot Support Totem Skills, and does not modify Skills used by Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_fissure_on_landing_create_X_fissures_on_impact
|static_stat1_value                      = 3
|stat_text                               = Supported Skills create 3 Fissures on landing

{{c|gem|Fissures}}
{{c|gemdesc|Creates multiple Fissures when landing with Supported Skill.}}
Converts 80% of Physical Damage to Fire Damage
Attack Damage of this skill is 35% of Default Attack Damage
Fissure length is 1.5 metres
Fissure duration is 6 seconds
Limit 9 Fissures allowed
|level1                                  = True
|release_version                         = 0.3.0
}}

Crater is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Triggered Skill no longer has Attack Damage of this skill is 35% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 50-109% Weapon Damage at level 20.
* Fissures now last for 10 seconds (previously 6).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
