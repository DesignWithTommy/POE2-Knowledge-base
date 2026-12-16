# Static Shocks
source: https://www.poe2wiki.net/wiki/Static_Shocks
last_edit: 2026-12-09T17:30:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Duration support gems, Intelligence support gems, Lightning support gems, Spell support gems, Sustained support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Static Shocks
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemStaticShocks
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Sustained, Lightning, Duration
|gem_tier                                = 3
|skill_id                                = SupportStaticShocksPlayer
|additional_skill_ids                    = TriggeredStaticShocksPlayer
|support_gem_category                    = Static Shocks
|gem_description                         = Supports Skills which can Hit enemies. Shocking an enemy with Supported Skills Triggers Static Shocks, causing that enemy to become a source of Lightning damage sending pulses towards nearby enemies.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = grounding_shocks_chance_%_to_create_orb_on_shocking_enemy
|static_stat1_value                      = 100
|stat_text                               = Supported Skills Trigger Static Shocks when Shocking an enemy
|level1                                  = True
|release_version                         = 0.4.0
}}

Static Shocks is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
* A number of Support Gems that required you to Shock an enemy now also function when Electrocuting an enemy. This includes Coursing Current, Electromagnetism, Thrill of the Kill and Static Shocks.
}}
{{Version history table row|0.5.0|
* Static Shocks: Updated description to clarify that it Triggers from Shocking Hits.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
