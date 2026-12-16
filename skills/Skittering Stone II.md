# Skittering Stone II
source: https://www.poe2wiki.net/wiki/Skittering_Stone_II
last_edit: 2026-12-09T16:36:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Minion support gems, Physical support gems, Strength support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Skittering Stone II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemSkitteringStoneTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Minion, Trigger, Physical, Duration
|gem_tier                                = 4
|skill_id                                = SupportSkitteringStonePlayerTwo
|additional_skill_ids                    = TriggeredSkitteringStonePlayerTwo
|support_gem_category                    = Skittering Stone
|gem_description                         = Supports Skills which create shatterable earthen objects. After killing enough Enemies in range of these objects, they will shatter, releasing skittering stone Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_chance_to_trigger_hatching_elementals_%
|static_stat1_value                      = 100
|static_stat2_id                         = support_hatching_elementals_hatch_after_X_deaths_in_radius
|static_stat2_value                      = 5
|static_stat3_id                         = support_hatching_elementals_base_radius
|static_stat3_value                      = 40
|stat_text                               = After 5 Enemies are killed within 4 metres of objects created by Supported Skills, they will shatter and Trigger Skittering Stones

{{c|gem|Skittering Stones}}
{{c|gemdesc|Creates Skittering Stone Minions from shattered objects created by Supported Skill.}}
Minions from this skill have 1% increased Damage per 1 of your Strength
Creates 2 Skittering Stone
Level of Minions is based on Level of Triggering Skill
Minion duration is 20 seconds
Limit 12 Skittering Stones
|level1                                  = True
|inventory_icon                          = Skittering Stone I
|release_version                         = 0.3.0
}}

Skittering Stone II is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Each Earthen Formation created by Supported Skills now Triggers Skittering Stones when shattered (previously after killing 5 Enemies), and Skittering Stone now creates 1 Skittering Stone (previously 2).
* The Minion behaviour has been improved, allowing them to aggro onto enemies more consistently.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
