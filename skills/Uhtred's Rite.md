# Uhtred's Rite
source: https://www.poe2wiki.net/wiki/Uhtred%27s_Rite
last_edit: 2026-12-09T15:03:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Items without a release version, Lineage support gems

{{Item
|rarity_id                               = normal
|name                                    = Uhtred's Rite
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 65
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemUhtredsRite
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|required_level                          = 65
|gem_tags                                = Support, Lineage, Duration
|gem_tier                                = 0
|skill_id                                = SupportUhtredsRitePlayer
|support_gem_category                    = Uhtred's Rite
|flavour_text                            = "To control the stars, we swallow the firmament.
We imbibe the truth. We are filled with the void.
We embrace the vast emptiness, or we die."
|gem_description                         = Supports skills with Cooldowns, causing them to grant Overflowing Chalice when used. Supported skills deal more damage during the effect of your Life Flask and have increased Mana Cost Efficiency during the effect of your Mana Flask.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_uhtreds_chalice_buff_on_skill_use_duration_ms_per_1000_ms_cooldown
|static_stat1_value                      = 1000
|static_stat2_id                         = support_uhtreds_chalice_damage_+%_final_during_life_flask
|static_stat2_value                      = 20
|static_stat3_id                         = base_mana_cost_efficiency_+%_during_mana_flask
|static_stat3_value                      = 20
|stat_text                               = Supported Skills grant Overflowing Chalice when used, for 1 second per 1 second of their cooldown
Supported Skills deal 20% more damage during
effect of any Life Flask
Supported Skills have 20% increased Mana
Cost Efficiency during effect of any Mana Flask
|level1                                  = 1
|drop_text                                  = Drops from Uhtred, the Stardrinker.
}}

Uhtred's Rite is a lineage support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Supported Skills 20% more Damage if you've used a Life Flask in the past 8 seconds (previously during flask effect), and 20% increased Mana Cost Efficiency if you've used a Mana Flask in the past 8 seconds (previously during Flask Effect).
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
