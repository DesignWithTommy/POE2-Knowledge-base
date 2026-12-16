# Minion Pact I
source: https://www.poe2wiki.net/wiki/Minion_Pact_I
last_edit: 2026-06-01T17:37:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Minion support gems

{{Item
|rarity_id                               = normal
|name                                    = Minion Pact I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemMinionPact
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion
|gem_tier                                = 1
|skill_id                                = SupportMinionPactPlayer
|support_gem_category                    = Minion Pact
|gem_description                         = Supports damaging skills you use yourself, draining the life from one of your Minions on use in order to boost the skill's damage. Only takes effect if you have a Minion with enough life to drain the full amount.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_minion_pact_user_life_%_removed_from_nearby_minion
|static_stat1_value                      = 100
|static_stat2_id                         = support_minion_pact_damage_+%_final
|static_stat2_value                      = 30
|stat_text                               = Supported Skills remove 100% of your maximum Life from a nearby Minion on use to deal 30% more damage
|level1                                  = 1
|inventory_icon                          = Blue support gem placeholder
|release_version                         = 0.1.0
}}

Minion Pact I is a support gem.

__TOC__

## Skill functions and interactions
Synergize well with any minion skill supported by Minion Instability.

A minion must have current life equal to or higher than 150% of the character's maximum life in order for it to be targetable by this effect.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Minion Pact" renamed to "Minion Pact I"
}}
{{Version history table row|0.2.0|
* Minion Pact now causes Supported Skills to remove 100% of your maximum Life from a nearby Minion on use to deal 30% more Damage (previously 40%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
