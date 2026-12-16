# Charge Profusion I
source: https://www.poe2wiki.net/wiki/Charge_Profusion_I
last_edit: 2026-06-01T17:36:33Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems

{{Item
|rarity_id                               = normal
|name                                    = Charge Profusion I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemProfusion
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support
|gem_tier                                = 1
|skill_id                                = SupportChargeProfusionPlayer
|support_gem_category                    = Charge Profusion
|gem_description                         = Supports skills that can generate Charges, giving them a chance to generate an additional Charge when they do so.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = chance_to_gain_1_more_charge_%
|static_stat1_value                      = 30
|stat_text                               = Supported Skills have 30% chance to
grant an additional Charge
|level1                                  = 1
|release_version                         = 0.1.0
}}

Charge Profusion I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* A number of Support Gems with simple effects have been renamed with names that more obviously hint at their functionality.
* "Profusion" renamed to "Charge Profusion I"
}}
{{Version history table row|0.2.0c|
* Fixed a bug where the Profusion Support Gem was not working with the Disengage or Frenzied Riposte Skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
