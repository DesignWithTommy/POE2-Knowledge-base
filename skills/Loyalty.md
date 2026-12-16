# Loyalty
source: https://www.poe2wiki.net/wiki/Loyalty
last_edit: 2026-09-08T05:17:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Minion support gems

{{Item
|rarity_id                               = normal
|name                                    = Loyalty
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemLoyalty
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion
|gem_tier                                = 2
|skill_id                                = SupportLoyaltyPlayer
|support_gem_category                    = Loyalty
|gem_description                         = Supports Skills that create Companions which can be damaged. Minions created by Supported Skills take a portion of Hit Damage you would otherwise have taken, but have lowered maximum Life.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = companion_takes_%_damage_before_you_from_support
|static_stat1_value                      = 10
|static_stat2_id                         = support_trusty_companion_minion_life_+%_final
|static_stat2_value                      = -30
|stat_text                               = 10% of Damage from Hits is taken from Supported Companion's Life before you
Minions from Supported Skills have 30% less maximum Life
|level1                                  = 1
|release_version                         = 0.2.0
}}

Loyalty is a support gem.

__TOC__

## Skill functions and interactions
The 10% of Damage from Hits is taken from Supported Companion's Life before you stat stacks additively if this support is used on multiple different Companions.

Note that this stat does not function while a companion is immune to damage, even conditionally, such as from Proximal Tangibility.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
