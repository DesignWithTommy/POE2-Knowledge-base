# Retreat I
source: https://www.poe2wiki.net/wiki/Retreat_I
last_edit: 2026-06-01T17:42:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Retreat I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemRetreat
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Projectile
|gem_tier                                = 1
|skill_id                                = SupportRetreatPlayer
|support_gem_category                    = Retreat
|gem_description                         = Supports Skills which create Projectiles. Supported Skills deal more damage with Projectiles if you have struck with a Melee Hit in the last eight seconds, but cannot themselves deal Melee Damage.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_retreating_assault_melee_damage_+%_final
|static_stat1_value                      = -100
|static_stat2_id                         = support_retreating_assault_projectile_damage_+%_final_if_melee_hit_in_past_8_seconds
|static_stat2_value                      = 20
|stat_text                               = Supported Skills deal no Melee damage
Supported Skills deal 20% more Projectile Damage if you have Damaged an Enemy with a Melee Hit in the last eight seconds
|level1                                  = 1
|release_version                         = 0.2.0
}}

Retreat I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Retreat" renamed to "Retreat I"
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
