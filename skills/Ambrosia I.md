# Ambrosia I
source: https://www.poe2wiki.net/wiki/Ambrosia_I
last_edit: 2026-06-01T17:41:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Ambrosia I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemAmbrosia
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportAmbrosiaPlayer
|support_gem_category                    = Ambrosia
|gem_description                         = Supports Skills you use yourself which damage enemies with Hits. Supported Skills consume a percentage of your maximum Mana Flask charges, Gaining a percentage of damage as extra Lightning damage per Mana Flask charge consumed.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = gain_%_damage_as_lighting_per_mana_flask_charge_consumed
|static_stat1_value                      = 2
|static_stat2_id                         = consume_%_of_maximum_mana_flask_charges_on_skill_use
|static_stat2_value                      = 14
|stat_text                               = Supported Skills consume 14% of your maximum Mana Flask charges on use
Supported Skills Gain 2% of Damage as extra Lightning Damage per Mana Flask charge consumed
|level1                                  = 1
|release_version                         = 0.2.0
}}

Ambrosia I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Ambrosia I is now a Tier II support (previously Tier III).
* Ambrosia support is now Ambrosia I and consumes 14% of your Mana Flask's maximum charges, granting 2% of damage as extra Lightning damage per charge consumed (previously consumed 20% and granted 3% per charge consumed).
* Fixed a bug where Ambrosia Support and Concoct Support were granting their full benefits when only a portion of their desired flask charge consumption could be fulfilled. Both supports now only consume flask charges if their desired amount can be fully fulfilled.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
