# Salvo
source: https://www.poe2wiki.net/wiki/Salvo
last_edit: 2026-06-26T02:36:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Salvo
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemSalvo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Projectile
|gem_tier                                = 3
|skill_id                                = SupportSalvoPlayer
|support_gem_category                    = Additional Projectiles, Seal
|gem_description                         = Supports Attack Skills you use yourself which fire Projectiles, Sealing them over time. The Seals are broken when used, causing additional Projectiles to be fired. Projectiles from Supported Skills are fired in random directions. Cannot Support Skills which require Combo, have a Cooldown or which already gain Seals.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_is_sealed_skill
|static_stat1_value                      = 1
|static_stat2_id                         = base_maximum_seals_for_skill
|static_stat2_value                      = 6
|static_stat3_id                         = base_skill_seal_gain_interval_ms
|static_stat3_value                      = 1000
|static_stat4_id                         = random_projectile_direction
|static_stat4_value                      = 1
|static_stat5_id                         = skill_additional_projectiles_per_seal_broken
|static_stat5_value                      = 1
|stat_text                               = Supported Skills have a maximum of 6 Seals
Supported Skills gain a Seal every 1 second
Projectiles from Supported Skills are
fired in random directions
Supported Skills fire 1 additional Projectile per Seal broken
|level1                                  = 1
|release_version                         = 0.2.0
}}

Salvo is a support gem.

__TOC__

## Skill functions and interactions
For most ground-targeted area of effect skills, firing close to the player's own location will typically cause more area overlaps. This is most notable with projectiles that have a very short minimum distance, such as Gas Arrow or Explosive Shot.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Unleash, Expand, Salvo, and Freezing Salvo Supports all now use the same concept of Seals, instead of each having their own version. This means standardised rules for Seals that will be consistent for all cases, resulting in some behaviour changes. Supports granting Seals now consistently all have the Seal category.
* Freezing Salvo and Salvo Support previously had an extra restriction that the relevant skill could not gain Seals while you were performing that skill. This is no longer the case, bringing them into consistency with the other Seal mechanics.
* Salvo Support Previously gave a Seal every 2 seconds, up to a maximum of 3, and provided 2 projectiles per Seal. It now gains a Seal every 1 second, up to a maximum of 6, providing one projectile per Seal.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
