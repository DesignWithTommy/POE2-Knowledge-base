# Unsteady Tempo
source: https://www.poe2wiki.net/wiki/Unsteady_Tempo
last_edit: 2025-08-31T14:21:33Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Historical game content, Melee support gems, Strength support gems

{{Historical content}}
{{Item
|rarity_id                               = normal
|name                                    = Unsteady Tempo
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemUnsteadyTempo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, Melee
|gem_tier                                = 0
|skill_id                                = SupportUnsteadyTempoPlayer
|support_gem_category                    = Unsteady Tempo
|gem_description                         = Supports Melee Attack Skills you use yourself. Attacking with Supported Skills will cycle through various effects, with the first Attack in sequence inflicting Hobble on you. The second and third Attacks in sequence will powerfully scale chance to Critically Hit and overall damage, respectively, at which point the cycle will reset. Cannot Support Channelling Skills.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = unsteady_tempo_evasion_broken_as_%_of_life_on_first_hit
|static_stat1_value                      = 40
|static_stat2_id                         = unsteady_tempo_critical_strike_chance_+%_final_on_second_hit
|static_stat2_value                      = 30
|static_stat3_id                         = unsteady_tempo_damage_+%_final_on_third_hit
|static_stat3_value                      = 20
|stat_text                               = First Attack in sequence with Supported Skill inflicts Hobble on you equal to 40% of your Life
Second Attack in sequence with Supported Skill has 30% more chance to Critically Hit
Third Attack in sequence with
Supported Skill deals 20% more Damage
|level1                                  = True
|is_in_game                              = false
|release_version                         = 0.2.0
|removal_version                         = 0.3.0
}}

Unsteady Tempo is a support gem.

__TOC__

## Skill functions and interactions
The player using a skill supported by this gem will be inflicted with the debuff Hobble every first attack in a three-attack sequence.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Blood in the Eyes, Discombobulate, Unsteady Tempo, Unabating{{sic}}, Unbending, Untouchable, and Unyielding can no longer be engraved in the Gemcutting menu, and existing Gems will be deleted upon logging in.
* Removed "Critical" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0e|
* Fixed a bug where Unsteady Tempo was able to support Channelling Skills, though it had no effect when it did.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
