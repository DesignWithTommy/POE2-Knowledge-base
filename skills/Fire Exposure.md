# Fire Exposure
source: https://www.poe2wiki.net/wiki/Fire_Exposure
last_edit: 2026-06-01T17:35:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Fire support gems, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Fire Exposure
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemFireExposure
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Fire, Duration
|gem_tier                                = 4
|skill_id                                = SupportFireExposurePlayer
|support_gem_category                    = Fire Exposure
|gem_description                         = Supports any skill that Hits enemies, causing it to inflict Exposure when Igniting.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = inflict_exposure_for_x_ms_on_ignite
|static_stat1_value                      = 8000
|stat_text                               = Supported Skills inflict Exposure for 8 seconds on Igniting a target
|level1                                  = 1
|release_version                         = 0.1.0
}}

Fire Exposure is a support gem. It causes the supported skill to deal less damage but inflict fire exposure when it ignites and enemy.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0f|
* Fire Exposure and Lightning Exposure Supports have had their wording adjusted to make clear their effects apply to any target, not just Enemies. This is not a functional change, just a clarification of wording.
}}
{{Version history table row|0.1.0e|
* The Fire Exposure, Lightning Exposure and Cold Exposure Support Gems no longer penalize Damage of Supported Skills. They now have a Mana Cost Multiplier of 120%.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki=Feeding Frenzy Support}}
