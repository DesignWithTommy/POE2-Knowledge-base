# Bone Shrapnel
source: https://www.poe2wiki.net/wiki/Bone_Shrapnel
last_edit: 2026-12-09T16:04:05Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Intelligence support gems, Physical support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Bone Shrapnel
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemBoneShrapnel
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, AoE, Trigger, Physical
|gem_tier                                = 2
|skill_id                                = SupportBoneShrapnelPlayer
|additional_skill_ids                    = TriggeredBoneShrapnelPlayer
|support_gem_category                    = Bone Shrapnel
|gem_description                         = Supports Skills which Hit Enemies. Supported Skills trigger Bone Shrapnel explosions when killing Pinned Enemies.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = cannot_pin
|static_stat1_value                      = 1
|static_stat2_id                         = trigger_bone_shrapnel_explosion_on_killing_pinned_enemy
|static_stat2_value                      = 1
|stat_text                               = Supported Skills cannot cause Pin buildup
Supported Skills trigger Bone Shrapnel Explosions on killing Pinned Enemies
|level1                                  = True
|release_version                         = 0.2.0
}}

Bone Shrapnel is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
