# Expand
source: https://www.poe2wiki.net/wiki/Expand
last_edit: 2026-06-26T02:33:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Intelligence support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Expand
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemExpand
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE
|gem_tier                                = 5
|skill_id                                = SupportExpandPlayer
|support_gem_category                    = Seal, Increased Area of Effect
|gem_description                         = Supports Spells you cast yourself, Sealing them over time. The Seals are broken when cast, increasing area of effect. Cannot support Channelling Skills or Skills with a Cooldown or which already gain Seals.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_is_sealed_skill
|static_stat1_value                      = 1
|static_stat2_id                         = base_maximum_seals_for_skill
|static_stat2_value                      = 3
|static_stat3_id                         = skill_area_of_effect_+%_per_broken_seal
|static_stat3_value                      = 30
|static_stat4_id                         = support_%_of_total_cast_time_as_base_skill_seal_gain_interval
|static_stat4_value                      = 200
|stat_text                               = Supported Skills have a maximum of 3 Seals
Supported Skills get 30% increased area of effect per Seal broken
Supported Spells gain a Seal every 0.2% of cast time
|level1                                  = 1
|release_version                         = 0.4.0
}}

Expand is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Unleash, Expand, Salvo, and Freezing Salvo Supports all now use the same concept of Seals, instead of each having their own version. This means standardised rules for Seals that will be consistent for all cases, resulting in some behaviour changes. Supports granting Seals now consistently all have the Seal category.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
