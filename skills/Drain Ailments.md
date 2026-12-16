# Drain Ailments
source: https://www.poe2wiki.net/wiki/Drain_Ailments
last_edit: 2026-06-01T17:37:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Drain Ailments
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemDrainAilments
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell
|gem_tier                                = 3
|skill_id                                = SupportDrainedAilmentPlayer
|support_gem_category                    = Drain Ailments
|gem_description                         = Supports Spells that deal non-Ailment damage over time, causing them to consume Ailments on enemies it applies damage over time Debuffs to in order to deal substantially more damage over time.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_drained_ailment_damage_over_time_+%_final_if_ailment_consumed
|static_stat1_value                      = 35
|stat_text                               = Supported Skills Consume all Ailments of a random type on the target when inflicting damage over time Debuffs, causing the Debuff to deal 35% more damage if any Ailments were consumed
|level1                                  = 1
|release_version                         = 0.1.0
}}

Drain Ailments is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0f|
* Fixed a bug where Drain Ailments was not granting immunity to the consumed ailment, and was not triggering other consumption effects like Shard Scavenger.
* Fixed a bug where Drain Ailments Support would only consume a single copy of the chosen ailment in cases where the target had multiple copies applied to them.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
