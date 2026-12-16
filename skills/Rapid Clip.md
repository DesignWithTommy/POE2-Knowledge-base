# Rapid Clip
source: https://www.poe2wiki.net/wiki/Rapid_Clip
last_edit: 2026-12-09T14:37:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Rapid Clip
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemFreshClipTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 4
|skill_id                                = SupportFreshClipPlayerTwo
|support_gem_category                    = Fresh Clip
|gem_description                         = Supports Crossbow Skills, granting them more damage for each bolt reloaded by that Skill in the last 8 seconds.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_damage_+%_final_per_crossbow_bolt_reloaded_in_past_8_seconds
|static_stat1_value                      = 1
|stat_text                               = Supported Crossbow Skills deal 1% more Damage for
each bolt Reloaded by that skill in the past 8 seconds
|level1                                  = 1
|inventory_icon                          = Fresh Clip
|release_version                         = 0.3.0
}}

Rapid Clip is a support gem.

__TOC__

## Skill functions and interactions
* Any effect that causes the visible bolt counter on the supported skill to increase will contribute to Rapid Clip. For example, Auto Reload and Emergency Reload will provide damage, but 'chance to not consume a bolt' from Ammo Conservation I or Rampart Raptor will not.
* Reloading while the skill is still partially loaded will only count the missing bolts.
* The effect of Rapid Clip is not capped by the skill's maximum bolts. Multiple full reloads within 6 seconds can contribute simultaneously.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Fresh Clip II: Has been renamed to Rapid Clip.
* It now grants Supported Crossbow Skills deal 2% more Damage for each bolt Reloaded by that skill in the past 4 seconds (previously Supported Crossbow Skills deal 1% more Damage for each bolt Reloaded by that skill in the past 8 seconds).
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
