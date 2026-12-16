# Measured Ammo Conservation
source: https://www.poe2wiki.net/wiki/Measured_Ammo_Conservation
last_edit: 2026-12-09T14:07:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ammunition support gems, Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Measured Ammo Conservation
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemAmmoConservationThree
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Ammunition, Projectile
|gem_tier                                = 5
|skill_id                                = SupportAmmoConservationPlayerThree
|support_gem_category                    = Ammo Conservation
|gem_description                         = Supports Crossbow Ammunition Skills, granting a chance to not consume a Bolt when firing, at the cost of Reload speed.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = crossbow_attack_%_chance_to_not_consume_ammo
|static_stat1_value                      = 30
|static_stat2_id                         = support_ammo_conservation_crossbow_reload_speed_+%_final
|static_stat2_value                      = -20
|stat_text                               = Bolts fired by Supported Crossbow Attacks have 30% chance to not expend Ammunition
Supported Skills have 20% less Reload speed
|level1                                  = 1
|inventory_icon                          = Ammo Conservation I
|release_version                         = 0.3.0
}}

Measured Ammo Conservation is a support gem. Supports Crossbow Ammunition Skills, granting a chance to not consume a Bolt when firing.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Ammo Conservation III: Has been renamed to Measured Ammo Conservation
* Now grants Bolts Fired by Supported Crossbow Attacks have 35% chance to not expend Ammunition (previously 25%).
}}
{{Version history table row|0.3.0c|
* Chance to not consume crossbow ammo stats found on Ammo Conservation support gems and the Passive Skill Tree now roll their chance per ammo spent instead of once per skill use, meaning they interact correctly with the Hailstorm Rounds skill. Their wording has been updated accordingly.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
