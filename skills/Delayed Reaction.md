# Delayed Reaction
source: https://www.poe2wiki.net/wiki/Delayed_Reaction
last_edit: 2026-12-09T14:28:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Hazard support gems

{{Item
|rarity_id                               = normal
|name                                    = Delayed Reaction
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDelayedReaction
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Hazard
|gem_tier                                = 4
|skill_id                                = SupportDelayedReactionPlayer
|support_gem_category                    = Delayed Reaction
|gem_description                         = Supports Skills which create Hazards, causing those Hazards to only be able to trigger immediately after creation or at the end of their duration. Created Hazards have significantly lowered duration, and deal more damage.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = hazards_trigger_at_end_of_duration_instead
|static_stat1_value                      = 1
|static_stat2_id                         = support_sunblast_hazard_hazard_damage_+%_final
|static_stat2_value                      = 15
|static_stat3_id                         = support_sunblast_hazard_hazard_duration_+%_final
|static_stat3_value                      = -70
|stat_text                               = Hazards created by Supported Skills cannot be triggered by enemies unless triggered immediately on creation
Hazards created by Supported Skills trigger at
the end of their duration
Hazards created by Supported Skills deal 15% more Damage
Hazards created by Supported Skills have 70% less duration
|level1                                  = 1
|release_version                         = 0.2.0
}}

Delayed Reaction is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Hazards with no duration a Base Duration of 2 seconds.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
