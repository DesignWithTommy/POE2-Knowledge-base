# Extraction
source: https://www.poe2wiki.net/wiki/Extraction
last_edit: 2026-06-01T17:40:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaos support gems, Intelligence support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Extraction
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemExtraction
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, Chaos
|gem_tier                                = 3
|skill_id                                = SupportExtractionPlayer
|support_gem_category                    = Extraction
|gem_description                         = Supports Spell Skills which cause Damaging Hits. Using supported Spells will cause you to Sacrifice a portion of your Life on use, gaining extra Chaos Damage in exchange. Does not support Persistent Skills, Minion Skills, or Triggered Skills.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = non_skill_base_all_damage_%_to_gain_as_chaos
|static_stat1_value                      = 35
|static_stat2_id                         = sacrifice_%_life_on_skill_use
|static_stat2_value                      = 10
|stat_text                               = Supported Skills Gain 35% of Damage as extra Chaos Damage
Supported Skills Sacrifice 10% of Life on use
|level1                                  = 1
|release_version                         = 0.1.0
}}

Extraction is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Added the missing Chaos tag to extraction support.
}}
{{Version history table row|0.2.0|
* Controlled Destruction and Extraction Supports now correctly are not socketable into Skills which had Secondary damaging hits, but no Spell damage hits. These supports were never scaling damage of these skills, and were just incorrectly socketable.
* Extraction now causes Supported Skills to Gain 35% of Damage as extra Chaos Damage (previously 25%).
* Added "Spell" gem tag.{{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
