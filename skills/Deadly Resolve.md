# Deadly Resolve
source: https://www.poe2wiki.net/wiki/Deadly_Resolve
last_edit: 2026-12-09T16:15:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Channelling support gems, Physical support gems, Staged support gems, Strength support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Deadly Resolve
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDeadlyResolve
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Trigger, Physical, Channelling, Staged
|gem_tier                                = 3
|skill_id                                = SupportDeadlyResolvePlayer
|additional_skill_ids                    = TriggeredDeadlyResolvePlayer
|support_gem_category                    = Deadly Resolve
|gem_description                         = Supports Channelling Skills you use yourself. While Channelling Supported Skills, periodically gain stages of Deadly Resolve. Expend a stage of Deadly Resolve when an enemy Hits you to Trigger a deadly slash towards that enemy, dealing more damage based on your Armour.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = dangerous_resolve_explosion_cooldown_ms
|static_stat1_value                      = 300
|static_stat2_id                         = dangerous_resolve_stack_duration_ms
|static_stat2_value                      = 10000
|static_stat3_id                         = gain_dangerous_resolve_stack_per_X_ms_channeling
|static_stat3_value                      = 1000
|static_stat4_id                         = maximum_dangerous_resolve_stacks
|static_stat4_value                      = 3
|stat_text                               = Can Trigger Deadly Resolve once every 0.3 seconds
Stage duration is 10 seconds
Gain a stage every 1 second
3 maximum stages
|level1                                  = True
|release_version                         = 0.4.0
}}

Deadly Resolve is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 90-438% Attack Damage at gem levels 1-20 (previously 90-367%).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0c|
* Updated Deadly Resolves description to clarify that stages are expended when triggered.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
