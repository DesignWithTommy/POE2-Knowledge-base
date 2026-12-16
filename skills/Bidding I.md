# Bidding I
source: https://www.poe2wiki.net/wiki/Bidding_I
last_edit: 2026-06-01T17:41:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Command support gems, Intelligence support gems, Minion support gems

{{Item
|rarity_id                               = normal
|name                                    = Bidding I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemBidding
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion, Command
|gem_tier                                = 2
|skill_id                                = SupportBiddingPlayer
|support_gem_category                    = Bidding
|gem_description                         = Supports Minion Skills. Supported Minions deal more damage and have increased Cooldown Recovery Rate with Command Skills.
|static_cost_multiplier                  = 130
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = minion_command_skill_cooldown_speed_+%
|static_stat1_value                      = 20
|static_stat2_id                         = support_command_skill_damage_+%_final
|static_stat2_value                      = 20
|stat_text                               = Supported Minions have 20% increased Cooldown Recovery Rate for Command Skills
Supported Minions' Command Skills deal 20% more Damage
|level1                                  = 1
|release_version                         = 0.1.0e
}}

Bidding I is a support gem.

__TOC__

## Skill functions and interactions
Minions Command skills, such as Skeletal Arsonist's, get empowered by this support, increased the amount of damage dealt by the command skill on usage.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Bidding" renamed to "Bidding I"
}}
{{Version history table row|0.2.0|
* Added "Command" and "Minion" gem tags.{{undocumented}}
}}
{{Version history table row|0.1.0e|
* Added the Bidding Support Gem. Which can be used to give more damage to the Command Skills of Supported Minions.
* The Bidding Support now grants 30% more Damage to Minion Command Skills (from 20%).{{Efn|name=0.1.0e}}
}}
{{Version history table end}}

## Notes
{{Notelist|notes=
{{efn|name=0.1.0e|A note on balance adjustment was included for this support gem, despite it being introduced to the game in the same patch.}}
}}

{{Navbox Skills}}
