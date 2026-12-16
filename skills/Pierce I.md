# Pierce I
source: https://www.poe2wiki.net/wiki/Pierce_I
last_edit: 2026-06-01T17:35:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Projectile support gems

{{about|the support gem|the projectile behaviour|Pierce}}
{{Item
|rarity_id                               = normal
|name                                    = Pierce I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemPierce
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Projectile
|gem_tier                                = 1
|skill_id                                = SupportPiercePlayer
|support_gem_category                    = Pierce
|gem_description                         = Supports Projectile skills, making their Projectiles Pierce an enemy but deal less damage after doing so.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_chance_to_pierce_%
|static_stat1_value                      = 100
|static_stat2_id                         = support_pierce_projectile_damage_+%_final_if_pierced_enemy
|static_stat2_value                      = -20
|stat_text                               = Projectiles from Supported Skills Pierce an Enemy
Projectiles from Supported Skills deal 20% less Damage if they've Pierced an enemy
|level1                                  = 1
|release_version                         = 0.1.0
}}

Pierce I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Pierce" renamed to "Pierce I"
}}
{{Version history table row|0.2.0|
* Pierce now causes Projectiles from Supported Skills to deal 20% less Damage if they've Pierced an enemy (previously 30%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Pierce Support}}
