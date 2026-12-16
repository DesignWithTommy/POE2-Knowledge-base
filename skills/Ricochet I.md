# Ricochet I
source: https://www.poe2wiki.net/wiki/Ricochet_I
last_edit: 2026-12-09T14:56:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Ricochet I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemRicochet
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Projectile
|gem_tier                                = 2
|skill_id                                = SupportRicochetPlayer
|support_gem_category                    = Ricochet
|gem_description                         = Supports any Skill which creates Projectiles, giving those Projectiles a chance to Chain when impacting terrain.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = projectile_chance_to_chain_1_extra_time_from_terrain_%
|static_stat1_value                      = 40
|stat_text                               = Projectiles from Supported Skills have 40% chance to Chain an additional time from terrain
|level1                                  = 1
|release_version                         = 0.1.0
}}

Ricochet I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Projectiles from Supported Skills have 75% chance to Chain an additional time from terrain (previously 40%), and now has a Cost Multiplier of 120% (previously 100%).
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Ricochet" renamed to "Ricochet I"
}}
{{Version history table row|0.1.0e|
* The Ricochet Support now has 40% chance to Chain from Terrain (from 20%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
