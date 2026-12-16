# Ammo Conservation I
source: https://www.poe2wiki.net/wiki/Ammo_Conservation_I
last_edit: 2026-06-01T17:40:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ammunition support gems, Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Ammo Conservation I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemAmmoConservation
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Ammunition, Projectile
|gem_tier                                = 2
|skill_id                                = SupportAmmoConservationPlayer
|support_gem_category                    = Ammo Conservation
|gem_description                         = Supports Crossbow Ammunition Skills, granting a chance to not consume a Bolt when firing.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = crossbow_attack_%_chance_to_not_consume_ammo
|static_stat1_value                      = 20
|stat_text                               = Bolts fired by Supported Crossbow Attacks have 20% chance to not expend Ammunition
|level1                                  = 1
|release_version                         = 0.1.0
}}

Ammo Conservation I is a support gem. Supports Crossbow Ammunition Skills, granting a chance to not consume a Bolt when firing.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0c|
* Chance to not consume crossbow ammo stats found on Ammo Conservation support gems and the Passive Skill Tree now roll their chance per ammo spent instead of once per skill use, meaning they interact correctly with the Hailstorm Rounds skill. Their wording has been updated accordingly.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Ammo Conservation" renamed to "Ammo Conservation I"
* Added "Ammunition" and "Projectile" gem tags. {{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
