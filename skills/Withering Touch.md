# Withering Touch
source: https://www.poe2wiki.net/wiki/Withering_Touch
last_edit: 2026-12-09T15:08:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaos support gems, Duration support gems, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Withering Touch
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemWitheringTouch
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Chaos, Duration
|gem_tier                                = 1
|skill_id                                = SupportWitheringTouchPlayer
|support_gem_category                    = Withering Touch
|gem_description                         = Supports any skill that Hits enemies, giving it a chance to Wither enemies on Hit.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_withered_base_duration_ms
|static_stat1_value                      = 4000
|static_stat2_id                         = support_withering_touch_damage_+%_final
|static_stat2_value                      = -25
|static_stat3_id                         = wither_on_hit_chance_rollovercapped
|static_stat3_value                      = 1
|static_stat4_id                         = withered_on_hit_chance_%_for_every_100%_target_ailment_threshold_dealt_as_chaos_damage
|static_stat4_value                      = 175
|stat_text                               = Withered lasts 4 seconds
Supported Skills deal 25% less Damage
Chance to inflict Withered on Hit with Supported
Skills can Surpass 100%
Supported Skills have 1% chance to inflict
Withered on Hit for every 0.57% of enemy
Ailment Threshold dealt as Chaos damage
|level1                                  = 1
|release_version                         = 0.1.0
}}

Withering Touch is a support gem.

__TOC__

## Skill functions and interactions
Surpassing chance: When chance exceeds 100%, the result occurs once for each 100% chance you have, plus a normal percentage chance for it to occur again based on the remaining value.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has Supported Skills deal 25% less Damage.
}}
{{Version history table row|0.2.0|
* Withering Touch now has a chance to apply Withered based on the amount of chaos damage dealt by the hit (from always applying a single stack), and allows that chance to roll over beyond 100% to potentially apply multiple stacks with large hits.
}}
{{Version history table row|0.1.0e|
* The Withering Touch Support now has 25% less Damage (from 50%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Withering Touch Support}}
