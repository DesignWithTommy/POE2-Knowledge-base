# Crackling Barrier
source: https://www.poe2wiki.net/wiki/Crackling_Barrier
last_edit: 2026-12-09T21:56:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Channelling support gems, Intelligence support gems, Lightning support gems

{{Item
|rarity_id                               = normal
|name                                    = Crackling Barrier
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemCracklingBarrier
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Lightning, Channelling
|gem_tier                                = 2
|skill_id                                = SupportCracklingBarrierPlayer
|support_gem_category                    = Crackling Barrier
|gem_description                         = Supports Channelling Skills. While Channelling Supported Skills, you gain Lightning Thorns based off of your maximum Mana.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = return_%_of_maximum_mana_as_lightning_damage_to_attacker_while_channelling
|static_stat1_value                      = 15
|stat_text                               = Gain 15% of your maximum Mana as Lightning Thorns Damage while Channelling Supported Skills
|level1                                  = 1
|release_version                         = 0.2.0
|drop_enabled                            = false
|removal_version                         = 1.0.0
}}

Crackling Barrier is a support gem. When you retaliate with Thorns while channelling the supported skill, you deal Lightning damage equal to 15% of your maximum Mana.

__TOC__

## Skill functions and interactions
At least for the purposes of Crackling Barrier, while Channelling Supported Skills includes parts of the skill that occur after releasing the button. For example, while hitting with Perfect Strike, even though you do not actually swing until after the button is released. This means that if supported by both Crackling Barrier and Barbs I, Perfect Strike can hit enemies with the lightning thorns damage based on your maximum mana. (This combo is unique to Perfect Strike, as it is the only skill to meet the requirements for both support gems.)

Crackling Barrier seems to have a bug with Parry and Raise Shield, as it does nothing for these skills even though it can support them. Crackling Barrier works as expected with Resonating Shield, however.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Can no longer be obtained.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
