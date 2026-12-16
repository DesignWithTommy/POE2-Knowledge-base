# Burning Inscription
source: https://www.poe2wiki.net/wiki/Burning_Inscription
last_edit: 2026-12-09T16:05:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Intelligence support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Burning Inscription
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemBurningInscription
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, AoE, Trigger, Fire
|gem_tier                                = 4
|skill_id                                = SupportBurningRunesPlayer
|additional_skill_ids                    = TriggeredBurningRunesPlayer
|support_gem_category                    = Burning Inscription
|gem_description                         = Supports any Skill which creates Runic Inscriptions when Cast, causing those Runic Inscriptions to trigger Burning Inscription when they expire. Burning Inscription is a Spell which creates Ignited Ground based off of your Maximum Mana.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = triggers_burning_runes_on_placing_ground_rune
|static_stat1_value                      = 1
|stat_text                               = Supported Skills trigger Burning Inscription after their Runic Inscriptions expire

{{c|gem|Burning Inscription}}
{{c|gemdesc|Create Ignited Ground Igniting Enemies based on a percentage of your Maximum Mana.}}
Create Ignited Ground, Igniting enemies as though dealing Fire Damage equal to 20% of your Maximum Mana
Ignited Ground radius is 2 metres
Ignited Ground duration is 4 seconds
|level1                                  = True
|release_version                         = 0.1.0
}}

Burning Inscription is a support gem which triggers the Burning Inscription skill when a skill that creates a Runic Inscription expires.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.2.0|
* Burning Inscription now has a 110% Cost Multiplier (previously 100%).
* Added "Trigger" gem tag.{{undocumented}}
* Fixed an issue where some Triggered Skills were able to generate Energy, such as Burning Inscription.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
