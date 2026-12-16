# Creeping Chill
source: https://www.poe2wiki.net/wiki/Creeping_Chill
last_edit: 2026-12-09T16:13:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Cold support gems, Intelligence support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Creeping Chill
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemCreepingChill
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, AoE, Trigger, Cold
|gem_tier                                = 1
|skill_id                                = SupportCreepingChillPlayer
|additional_skill_ids                    = TriggeredCreepingChillPlayer
|support_gem_category                    = Creeping Chill
|gem_description                         = Supports any Skill that creates Ice Crystals, causing that Skill to Consume a Power Charge if possible to create Chilled Ground around the Crystal.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_creeping_chill_consume_X_power_charges_to_trigger_on_ice_crystals
|static_stat1_value                      = 1
|stat_text                               = Consume a Power Charge to Trigger Creeping Chill on an Ice Crystal created by Supported Skills
|level1                                  = True
|release_version                         = 0.4.0
}}

Creeping Chill is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now deals Cold damage per second based on the level of the supported skill, dealing 9.7-469.6 Cold Damage per second at gem levels 1-20.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
