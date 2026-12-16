# Poison Spores
source: https://www.poe2wiki.net/wiki/Poison_Spores
last_edit: 2026-12-09T16:32:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Buff support gems, Chaos support gems, Dexterity support gems, Duration support gems, Physical support gems, Plant support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Poison Spores
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemPoisonSpores
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Buff, AoE, Trigger, Physical, Chaos, Duration, Plant
|gem_tier                                = 3
|skill_id                                = SupportPoisonSpores
|additional_skill_ids                    = TriggeredPoisonSporesPustule
|support_gem_category                    = Poison Spores
|gem_description                         = Supports Plant Skills which Hit enemies. Supported Skills Trigger Toxic Pustule on Hitting an enemy.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = trigger_poison_spore_pustule
|static_stat1_value                      = 1
|stat_text                               = Supported Skills Trigger Toxic Pustule on Hitting an enemy
|level1                                  = True
|release_version                         = 0.4.0
}}

Poison Spores is a support gem.

__TOC__

## Skill functions and interactions
The pustule created by poison spores has its damage based on the Main Hand weapon in the Weapon set of the skill that was used to Trigger it.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Pustule Explosion now Deals 38-110% Attack Damage at gem levels 1-20 (previously 38-119%).
* Now has a Cooldown of 1 second (previously 0.1 second).
* The Pustule Explosion has been changed to allow for smoother progression when gaining gem levels.
* Previously the per level poison damage required for the pustules to detonate faster could result in players forgoing levelling up their Poison Spores support as pustules would take too long to Detonate. While this can still occur this has been significantly improved.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
