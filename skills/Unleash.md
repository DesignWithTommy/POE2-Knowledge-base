# Unleash
source: https://www.poe2wiki.net/wiki/Unleash
last_edit: 2026-12-07T01:21:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Spell support gems

{{about|the support gem||Unleash (disambiguation)}}
{{Item
|rarity_id                               = normal
|name                                    = Unleash
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemUnleash
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell
|gem_tier                                = 1
|skill_id                                = SupportUnleashPlayer
|support_gem_category                    = Seal
|gem_description                         = Supports Repeatable Spells you cast yourself, Sealing them over time. The Seals are broken when cast, each causing the Spell to Repeat. Cannot support skills with a Cooldown or which already gain Seals.
|static_cost_multiplier                  = 150
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_is_sealed_skill
|static_stat1_value                      = 1
|static_stat2_id                         = base_maximum_seals_for_skill
|static_stat2_value                      = 2
|static_stat3_id                         = skill_rapid_fire_repeats_per_broken_seal
|static_stat3_value                      = 1
|static_stat4_id                         = support_%_of_total_cast_time_as_base_skill_seal_gain_interval
|static_stat4_value                      = 200
|static_stat5_id                         = support_spell_rapid_fire_repeat_use_damage_+%_final
|static_stat5_value                      = -50
|stat_text                               = Supported Skills have a maximum of 2 Seals
Supported Skills Repeat 1 time per Seal broken
Supported Spells gain a Seal every 200% of cast time
Supported Skills deal 50% less Damage when Repeating
|level1                                  = 1
|inventory_icon                          = Unleash
|release_version                         = 0.1.0
}}

Unleash is a support gem.

__TOC__

## Skill functions and interactions
Unleash may have interactions with Payoff skills such as Cold Snap, where an effect is consumed but the 'Payoff' effect occurs one additional time per seal (with reduced damage).

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Unleash, Expand, Salvo, and Freezing Salvo Supports all now use the same concept of Seals, instead of each having their own version. This means standardised rules for Seals that will be consistent for all cases, resulting in some behaviour changes. Supports granting Seals now consistently all have the Seal category.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Unleash Support}}

## References
{{Reflist}}
