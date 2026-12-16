# Concoct I
source: https://www.poe2wiki.net/wiki/Concoct_I
last_edit: 2026-06-01T17:41:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Concoct I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemConcoct
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportConcoctPlayer
|support_gem_category                    = Concoct
|gem_description                         = Supports Skills you use yourself which Damage enemies with Hits. Supported Skills consume a percentage of your maximum Life Flask charges, inflicting more powerful Bleeding based on Life Flask charges consumed.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_concoct_bleed_effect_+%_final_per_life_flask_charge_consumed
|static_stat1_value                      = 3
|static_stat2_id                         = consume_%_of_maximum_life_flask_charges_on_skill_use
|static_stat2_value                      = 20
|stat_text                               = Supported Skills consume 20% of your maximum Life Flask charges on use
Supported Skills have 3% more Magnitude of Bleeding they inflict per Life Flask charge consumed
|level1                                  = 1
|release_version                         = 0.2.0
}}

Concoct I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Fixed a bug where Ambrosia Support and Concoct Support were granting their full benefits when only a portion of their desired flask charge consumption could be fulfilled. Both supports now only consume flask charges if their desired amount can be fully fulfilled.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Concoct" renamed to "Concoct I"
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
