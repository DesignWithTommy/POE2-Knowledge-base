# Caltrops
source: https://www.poe2wiki.net/wiki/Caltrops
last_edit: 2026-12-10T00:39:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Dexterity support gems, Duration support gems, Hazard support gems, Projectile support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Caltrops
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCaltrops
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, AoE, Projectile, Trigger, Duration, Hazard
|gem_tier                                = 3
|skill_id                                = SupportCaltropsPlayer
|additional_skill_ids                    = TriggeredCaltropsPlayer
|support_gem_category                    = Caltrops
|gem_description                         = Supports Ranged Spear Attacks. Supported Skills create Caltrops when Projectiles they create reach the end of their flight.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = trigger_caltrops_at_end_of_projectile_flight
|static_stat1_value                      = 1
|stat_text                               = {{c|gem|Support}}
Projectiles from Supported Skills trigger Caltrops when they reach the end of their flight

{{c|gem|Caltrops}}
{{c|gemproperty|Attack Time:}} {{c|value|0.00 sec}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|5.00%}}
Increases and reductions to Thorns Damage apply to Hit Damage with this skill
Maim on Hit
Caltrop radius is 0.5 metres
Caltrops land within a 3 metre radius of Projectile impact
Creates 1 Caltrop
Caltrop duration is 8 seconds
Deals 60% of your Dexterity as Physical Damage on Hit
|level1                                  = True
|release_version                         = 0.2.0
}}

Caltrops is a support gem.

__TOC__

## Skill functions and interactions
Caltrops damage scales with applicable generic damage modifiers, including damage with spears.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Triggered Skill no longer has Attack Damage of this skill is 75% of Default Attack Damage, instead now scaling with the level of the Supported Skill, dealing 75-234% of Weapon Damage at level 20.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|1.0.0|rel=before|
* Fixed a bug where Caltrops damage could not be scaled.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
