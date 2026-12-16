# Charged Mark
source: https://www.poe2wiki.net/wiki/Charged_Mark
last_edit: 2026-12-09T16:07:07Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Dexterity support gems, Duration support gems, Mark support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Charged Mark
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemChargedMark
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Mark, Duration
|gem_tier                                = 5
|skill_id                                = SupportChargedMarkPlayer
|additional_skill_ids                    = TriggeredChargedMarkPlayer
|support_gem_category                    = Charged Mark
|gem_description                         = Supports Mark Skills, causing them to Trigger Charged Mark when they are Activated. Charged Mark creates Shocked Ground at the target's location.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_trigger_shocked_ground_on_mark_activate
|static_stat1_value                      = 1
|stat_text                               = Supported Mark Skills Trigger Charged Mark when they are Activated
|level1                                  = True
|release_version                         = 0.4.0
}}

Charged Mark is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
