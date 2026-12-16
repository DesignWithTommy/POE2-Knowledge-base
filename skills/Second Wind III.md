# Second Wind III
source: https://www.poe2wiki.net/wiki/Second_Wind_III
last_edit: 2026-12-09T14:58:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems

{{Item
|rarity_id                               = normal
|name                                    = Second Wind III
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemSecondWindThree
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support
|gem_tier                                = 5
|skill_id                                = SupportSecondWindPlayerThree
|support_gem_category                    = Second Wind
|gem_description                         = Supports Skills which have a cooldown, giving them extra uses of that cooldown and causing them to recover your Life when a Skill is used and goes on cooldown. Cannot support Meta, instant, or Triggered Skills, and cannot modify the Skills of Minions.
|static_cost_multiplier                  = 150
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_cooldown_speed_+%_final
|static_stat1_value                      = -40
|static_stat2_id                         = restore_%_life_on_skill_use_per_1000_ms_cooldown
|static_stat2_value                      = 1
|static_stat3_id                         = support_double_number_of_cooldown_uses
|static_stat3_value                      = 1
|stat_text                               = Supported Skills have 40% less Cooldown Recovery Rate
When a Supported Skill is used and goes on cooldown, recover 1% of maximum Life per second of cooldown
Supported Skills have twice as many Cooldown Uses
|level1                                  = 1
|inventory_icon                          = Second Wind I
|release_version                         = 0.3.0
}}

Second Wind III is a support gem. It increases the number of uses of a cooldown skill, at the cost of longer cooldown time.

__TOC__

## Skill functions and interactions
Second Wind III has particular interactions with some skills that have a cooldown. Both instances of the cooldown operate independently from each other for skills, meaning it is possible to achieve 100% uptime on skills such as Lunar Blessing with enough skill effect duration or cooldown recovery by having one instance finish its cooldown while the other instance of the buff or skill is still active.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now specifies it Supports non-instant Skills you use yourself, instead of stating it cannot Support Meta, instant, or Triggered Skills, or Skills used by Minions.
* This is purely a description change.
}}
{{Version history table row|0.4.0|
* Second Wind III now has Restore 1% of maximum Life on use per one second cooldown of Supported Skills (previously 2%). Can no longer support Meta skills.
}}
{{Version history table row|0.3.1b|
* Second Wind III Support now only recovers life if the supported skill actually consumes a cooldown use.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki=Second Wind Support}}
