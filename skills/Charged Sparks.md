# Charged Sparks
source: https://www.poe2wiki.net/wiki/Charged_Sparks
last_edit: 2026-12-09T16:18:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Charged Sparks
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemEmpoweredSparks
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportEmpoweredSparksPlayer
|additional_skill_ids                    = TriggeredSparkEmpowerPlayer, TriggeredEmpoweredSparkPlayer
|support_gem_category                    = Empowered Sparks
|gem_description                         = Supports Skills which generate Charges. When generating Power Charge with Supported Skills, Empower some of your Attacks to Trigger Spark Projectiles on use.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_has_empowered_spark_support
|static_stat1_value                      = 1
|stat_text                               = 
|level1                                  = True
|release_version                         = 0.4.0
}}

Charged Sparks is a support gem.

__TOC__

## Skill functions and interactions
{{bug}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Empowered Sparks I: Has been renamed to Charged Sparks.
* Generating a Power Charge with Supported Skills now provides a buff that causes your next 3 Spell casts to Trigger Charged Sparks (previously Empowered 3 Attacks).
* It can no longer consume Cold-Infusions to Infuse Charged Sparks.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
