# Impact Shockwave
source: https://www.poe2wiki.net/wiki/Impact_Shockwave
last_edit: 2026-06-01T17:35:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Melee support gems, Strength support gems, Strike support gems

{{Item
|rarity_id                               = normal
|name                                    = Impact Shockwave
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemImpactShockwave
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Melee, Strike
|gem_tier                                = 1
|skill_id                                = ImpactShockwaveSupportPlayer
|support_gem_category                    = Impact Shockwave
|gem_description                         = Supports Melee Strike Skills and Wind Attack Skills, causing them to create an Aftershock that damages enemies around the target when they Heavy Stun an enemy.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_impact_shockwave_base_non_slam_aftershock_on_heavy_stun_radius
|static_stat1_value                      = 15
|stat_text                               = Supported Skills cause an Aftershock when they Heavy Stun an enemy, Damaging other enemies within 1.5 metres
Aftershocks caused this way cannot Stun
|level1                                  = 1
|release_version                         = 0.1.0
}}

Impact Shockwave is a support gem.

__TOC__

## Skill functions and interactions
No aftershock is created when heavy stunning an enemy with Staggering Palm linked with Impact Shockwave. This appears to be a bug.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Impact Shockwave support now actually makes aftershocks, allowing interaction with aftershock-specific area and damage modifiers. Previously it was actually a variant of Melee Splash, which did not benefit from those. This also allows a strike to cause both an Impact Shockwave aftershock, and melee splash, from the same hit.
* Impact Shockwave can now support non-strike Wind attacks.
}}
{{Version history table row|0.2.0b|
* Impact Shockwave now causes Supported Skills to cause an Aftershock when they Heavy Stun an Enemy, dealing the same damage to enemies within 1.5 metres (previously 1.8).{{undocumented}}
}}
{{Version history table row|0.2.0|
* Impact Shockwave now causes Supported Skills to cause an Aftershock when they Heavy Stun an Enemy, dealing the same damage to enemies within 1.8 metres (previously 2.0).
}}
{{Version history table row|0.1.0e|
* The Impact Shockwave Support now has an aftershock radius of 2 metres (from 1.4 metres).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=

}}

{{Navbox Skills}}
