# Culmination I
source: https://www.poe2wiki.net/wiki/Culmination_I
last_edit: 2026-12-09T14:27:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Conditional support gems, Dexterity support gems, Melee support gems

{{Item
|rarity_id                               = normal
|name                                    = Culmination I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCulmination
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Melee, Conditional
|gem_tier                                = 3
|skill_id                                = SupportCulminationPlayer
|support_gem_category                    = Culmination
|gem_description                         = Supports Melee Attack Skills. Supported Skills gain Combo when you successfully Strike Enemies with other Melee Attacks. Supported Skills reset their Combo on use, dealing more Damage the higher Combo you had on use. Cannot support skills which already gain Combo. Cannot modify the Skills of Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_maximum_number_of_combo_stacks
|static_stat1_value                      = 10
|static_stat2_id                         = base_combo_stacks_decay_delay_ms
|static_stat2_value                      = 4000
|static_stat3_id                         = support_culmination_damage_+%_final_per_combo_stack
|static_stat3_value                      = 3
|stat_text                               = Supported Skills can gain up to 10 Combo
Supported Skills expend all Combo on use
Supported Skills lose Combo if they
generate no Combo for 4 seconds
Supported Skills deal 3% more Damage per Combo expended
|level1                                  = 1
|release_version                         = 0.1.0
}}

Culmination I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now Support Skills you use yourself.
}}
{{Version history table row|0.4.0|
* Culmination I Support more damage per Combo now has a cap of 10 Combo.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Culmination" renamed to "Culmination I"
}}
{{Version history table row|0.2.0|
* Culmination now causes Supported Skills to deal 3% more Damage per Combo (previously 2%), and now lose Combo if you generate no Combo for 4 seconds (previously 3).
* Added "Conditional" gem tag.{{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
