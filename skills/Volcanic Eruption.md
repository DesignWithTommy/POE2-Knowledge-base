# Volcanic Eruption
source: https://www.poe2wiki.net/wiki/Volcanic_Eruption
last_edit: 2026-12-09T16:40:49Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Fire support gems, Melee support gems, Projectile support gems, Strength support gems, Strike support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Volcanic Eruption
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemVolcanicEruption
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Melee, Strike, Projectile, Trigger, Fire
|gem_tier                                = 2
|skill_id                                = SupportVolcanicEruptionPlayer
|additional_skill_ids                    = TriggeredVolcanicEruptionPlayer
|support_gem_category                    = Volcanic Eruption
|gem_description                         = Supports Melee Strike Skills you use yourself. Supported Skills trigger Volcanic Eruption on Hit against Ignited Enemies.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_volcanic_eruption_%_chance_to_trigger_vs_ignited_enemies
|static_stat1_value                      = 100
|stat_text                               = Supported Strikes trigger Volcanic Eruption on Hitting Ignited Enemies
|level1                                  = True
|release_version                         = 0.2.0
}}

Volcanic Eruption is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Triggered Skill no longer has Attack Damage of this skill is 20% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 20-62% of Weapon Damage at level 20.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Volcanic Eruption is now supportable by cooldown supports.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
