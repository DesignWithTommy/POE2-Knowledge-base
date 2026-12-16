# Culmination II
source: https://www.poe2wiki.net/wiki/Culmination_II
last_edit: 2026-12-09T14:28:08Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Conditional support gems, Dexterity support gems, Melee support gems

{{Item
|rarity_id                               = normal
|name                                    = Culmination II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCulminationTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Melee, Conditional
|gem_tier                                = 5
|skill_id                                = SupportCulminationPlayerTwo
|support_gem_category                    = Culmination
|gem_description                         = Supports Melee Attack Skills. Supported Skills gain Combo when you successfully Strike Enemies with other Melee Attacks. Supported Skills reset their Combo on use, dealing more Damage the higher Combo you had on use. Cannot support skills which already gain Combo. Cannot modify the Skills of Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = skill_maximum_number_of_combo_stacks
|static_stat1_value                      = 10
|static_stat2_id                         = base_combo_stacks_decay_delay_ms
|static_stat2_value                      = 6000
|static_stat3_id                         = support_culmination_damage_+%_final_per_combo_stack
|static_stat3_value                      = 4
|stat_text                               = Supported Skills can gain up to 10 Combo
Supported Skills expend all Combo on use
Supported Skills lose Combo if they
generate no Combo for 6 seconds
Supported Skills deal 4% more Damage per Combo expended
|level1                                  = 1
|inventory_icon                          = Culmination I
|release_version                         = 0.3.0
}}

Culmination II is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now Support Skills you use yourself.
}}
{{Version history table row|0.5.0|
* No longer has Combo count loss for Supported Skills occurs 50% slower. It now has Supported Skills lose Combo if you generate no Combo for 6 seconds (previously 4 seconds). Supported Skills Can now Gain up to 10 Combo (previously 20), and Supported Skills now Deal 4% more Damage Per Combo (previously 2%).
}}
{{Version history table row|0.4.0|
* Culmination II Support more damage per Combo now has a cap of 20 Combo. Now grants Supported Skills deal 2% more Damage per Combo (previously 3%).
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
