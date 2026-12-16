# Rearm I
source: https://www.poe2wiki.net/wiki/Rearm_I
last_edit: 2026-12-09T14:53:11Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Hazard support gems

{{Item
|rarity_id                               = normal
|name                                    = Rearm I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemRearm
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Hazard
|gem_tier                                = 3
|skill_id                                = SupportRearmPlayer
|support_gem_category                    = Rearm
|gem_description                         = Supports Skills which create Hazards. Hazards created by Supported Skills have a chance to be rearmed a short duration after triggering.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = hazard_rearm_%_chance
|static_stat1_value                      = 20
|stat_text                               = Hazards created by Supported Skills have 20% chance to rearm after they are triggered
|level1                                  = 1
|release_version                         = 0.2.0
}}

Rearm I is a support gem.

__TOC__

## Skill functions and interactions
Rearmed Hazards do not count towards the hazard's maximum limit.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now a Tier 1 Support Gem (previously Tier 3).
* Now grants 25% Surpassing Chance for Hazards to rearm after they are triggered (previously 20% chance).
}}
{{Version history table row|0.3.0|
* "Rearm" renamed to "Rearm I"
}}
{{Version history table row|0.2.0g|
* Hazards created by Rearming will no longer count towards the maximum allowance of that Hazard type.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
