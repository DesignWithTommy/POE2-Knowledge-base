# Second Wind I
source: https://www.poe2wiki.net/wiki/Second_Wind_I
last_edit: 2026-12-09T14:57:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems

{{Item
|rarity_id                               = normal
|name                                    = Second Wind I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemSecondWind
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportSecondWindPlayer
|support_gem_category                    = Second Wind
|gem_description                         = Supports Skills which have a cooldown, giving them extra uses of that cooldown. Cannot support Meta, instant, or Triggered Skills, and cannot modify the Skills of Minions.
|static_cost_multiplier                  = 150
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_cooldown_speed_+%_final
|static_stat1_value                      = -50
|static_stat2_id                         = support_double_number_of_cooldown_uses
|static_stat2_value                      = 1
|stat_text                               = Supported Skills have 50% less Cooldown Recovery Rate
Supported Skills have twice as many Cooldown Uses
|level1                                  = 1
|release_version                         = 0.1.0
}}

Second Wind I is a support gem. It increases the number of uses of a cooldown skill, at the cost of longer cooldown time.

__TOC__

## Skill functions and interactions
Second Wind I has particular interactions with some skills that have a cooldown. Both instances of the cooldown operate independently from each other for skills, meaning it is possible to achieve 100% uptime on skills such as Lunar Blessing with enough skill effect duration or cooldown recovery by having one instance finish its cooldown while the other instance of the buff or skill is still active.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now specifies it Supports non-instant Skills you use yourself, instead of stating it cannot Support Meta, instant, or Triggered Skills, or Skills used by Minions.
* This is purely a description change.
}}
{{Version history table row|0.4.0|
* Second Wind I can no longer support Meta skills.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Second Wind" renamed to "Second Wind I"
* Fixed a bug where Second Wind and Ingenuity could support minions with a commandable skill but have no effect. They can no longer support these skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki=Second Wind Support}}
