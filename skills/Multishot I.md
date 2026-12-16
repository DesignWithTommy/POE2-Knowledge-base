# Multishot I
source: https://www.poe2wiki.net/wiki/Multishot_I
last_edit: 2026-06-01T17:35:48Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Multishot I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemScattershot
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Projectile
|gem_tier                                = 1
|skill_id                                = SupportMultishotPlayer
|support_gem_category                    = Additional Projectiles
|gem_description                         = Supports Projectile skills, making them fire extra Projectiles. Also lowers Attack and Cast speed of supported skills, as well as lessening their damage.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = terrain_arrow_attachment_chance_reduction_+%
|static_stat1_value                      = 200
|static_stat2_id                         = support_multiple_damage_+%_final
|static_stat2_value                      = -35
|static_stat3_id                         = number_of_additional_projectiles
|static_stat3_value                      = 2
|static_stat4_id                         = support_scattershot_skill_speed_+%_final
|static_stat4_value                      = -20
|stat_text                               = Supported Skills deal 35% less Damage
Supported Skills fire 2 additional Projectiles
Supported Skills have 20% less Skill Speed
|level1                                  = 1
|release_version                         = 0.1.0
}}

Multishot I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* A number of Support Gems with simple effects have been renamed with names that more obviously hint at their functionality.
* "Scattershot" renamed to "Multishot I"
}}
{{Version history table row|0.2.0|
* Scattershot Support now has Supported Skills deal 35% less Damage (previously 20%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Lesser Multiple Projectiles Support}}
