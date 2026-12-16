# Delayed Gratification
source: https://www.poe2wiki.net/wiki/Delayed_Gratification
last_edit: 2026-06-05T02:49:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems

{{Item
|rarity_id                               = normal
|name                                    = Delayed Gratification
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDelayedGratification
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportDelayedGratificationPlayer
|support_gem_category                    = Delayed Gratification
|gem_description                         = Supports Skills which require some Condition to be met for use. Supported Skills can be used an additional time after their Condition has been met, but meeting that Condition is harder.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = conditional_skill_additional_usages_after_meeting_requirement
|static_stat1_value                      = 1
|static_stat2_id                         = conditional_skill_additional_usages_duration_ms
|static_stat2_value                      = 10000
|static_stat3_id                         = difficulty_of_meeting_conditional_requirement_+%
|static_stat3_value                      = 150
|stat_text                               = Supported Conditional Skills can be used an additional time within 10 seconds of using them after meeting their requirements
Conditional requirements of Supported Skills are 150% harder to meet
|level1                                  = 1
|release_version                         = 0.2.0
}}

Delayed Gratification is a support gem.

__TOC__

## Skill functions and interactions
The additional use ignores the supported skill's condition and does not expend any resources, such as charges and Combo. For Combos specifically, the combo counter on the skill will display the maximum amount, but no combo will be expended when used again.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
