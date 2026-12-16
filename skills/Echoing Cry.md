# Echoing Cry
source: https://www.poe2wiki.net/wiki/Echoing_Cry
last_edit: 2026-06-29T01:30:10Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Conditional support gems, Strength support gems, Warcry support gems

{{Item
|rarity_id                               = normal
|name                                    = Echoing Cry
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemEchoingCry
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Warcry, AoE, Conditional
|gem_tier                                = 4
|skill_id                                = SupportEchoingCryPlayer
|support_gem_category                    = Echoing Cry
|gem_description                         = Supports Warcries. Supported Skills Echo twice, and their area grows larger each time, but are less effective and require you to have travelled a certain distance before use.
|static_cost_multiplier                  = 150
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_unusable_until_moved_X_distance
|static_stat1_value                      = 100
|static_stat2_id                         = support_echoing_cry_area_of_effect_+%_final
|static_stat2_value                      = -50
|static_stat3_id                         = support_echoing_cry_damage_+%_final
|static_stat3_value                      = -40
|static_stat4_id                         = support_echoing_cry_warcry_monster_power_+%_final
|static_stat4_value                      = -50
|static_stat5_id                         = base_warcry_echo_X_times
|static_stat5_value                      = 2
|static_stat6_id                         = warcry_echo_delay_ms_from_support
|static_stat6_value                      = 1300
|static_stat7_id                         = warcry_echo_area_of_effect_+%_final_per_repeat
|static_stat7_value                      = 100
|stat_text                               = Supported Skills become usable after you have moved 10 metres
Supported Skills become unusable again after use
Supported Skills have 50% less Area of Effect
Supported Skills deal 40% less Damage
Supported Skills count enemies as having 50% less Power
Supported Skills Echo 2 times, with a 1.3 second delay
Supported Skills have 100% more area of effect per time they have Echoed
|level1                                  = 1
|release_version                         = 0.4.0
}}

Echoing Cry is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Fixed a bug where Echoing Cry was able to support Ancestral Cry. 
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
