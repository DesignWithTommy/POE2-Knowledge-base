# Punch Through
source: https://www.poe2wiki.net/wiki/Punch_Through
last_edit: 2026-12-09T14:52:01Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Dexterity support gems, Melee support gems

{{Item
|rarity_id                               = normal
|name                                    = Punch Through
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemPunchThrough
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Melee
|gem_tier                                = 3
|skill_id                                = SupportPunchThroughPlayer
|support_gem_category                    = Punch Through
|gem_description                         = Supports Melee Attack Skills. Supported Skills apply Easy Target when Knocking Back Enemies, causing the next Projectile Attack Hit they take to deal increased Damage.
|static_cost_multiplier                  = 115
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = apply_attack_projectile_weakness_%_per_1m_knockback
|static_stat1_value                      = 3
|stat_text                               = Supported Skills apply Easy Target on Knockback
Easy Target applied this way has a magnitude of 3% per metre of Expected Knockback Distance
|level1                                  = 1
|release_version                         = 0.2.0
}}

Punch Through is a support gem.

__TOC__

## Skill functions and interactions
* Easy Target: Easy Target is a Debuff which causes the next Projectile Attack Hit against the affected target to deal increased Damage, at which point the Debuff is consumed.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now applies Easy Target at a magnitude of 15% (previously 3% per metre of Expected Knockback Distance).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
