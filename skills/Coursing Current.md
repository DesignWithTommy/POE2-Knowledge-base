# Coursing Current
source: https://www.poe2wiki.net/wiki/Coursing_Current
last_edit: 2026-12-09T17:28:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaining support gems, Intelligence support gems, Lightning support gems, Projectile support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Coursing Current
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemDeadlyCurrent
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, Projectile, Trigger, Lightning, Chaining
|gem_tier                                = 1
|skill_id                                = SupportDeadlyCurrentPlayer
|additional_skill_ids                    = TriggeredDeadlyCurrentPlayer
|support_gem_category                    = Coursing Current
|gem_description                         = Supports Skills which Hit enemies. Shocking an enemy with Supported Skills Triggers Coursing Current, which sends Chaining Lightning Projectiles to nearby Drenched enemies.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_%_chance_to_trigger_deadly_current_on_shock
|static_stat1_value                      = 100
|stat_text                               = Trigger Coursing Current when a Hit from Supported Skills Shocks
|level1                                  = True
|release_version                         = 0.4.0
}}

Coursing Current is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* A number of Support Gems that required you to Shock an enemy now also function when Electrocuting an enemy. This includes Coursing Current, Electromagnetism, Thrill of the Kill and Static Shocks.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
