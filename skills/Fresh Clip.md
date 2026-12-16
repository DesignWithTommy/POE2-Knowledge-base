# Fresh Clip
source: https://www.poe2wiki.net/wiki/Fresh_Clip
last_edit: 2026-12-11T18:58:08Z
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Fresh Clip
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemFreshClip
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 2
|skill_id                                = SupportFreshClipPlayer
|support_gem_category                    = Fresh Clip
|gem_description                         = Supports Crossbow Skills, granting them more damage for each bolt reloaded by that Skill in the last 6 seconds.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_damage_+%_final_per_crossbow_bolt_reloaded_in_past_6_seconds
|static_stat1_value                      = 1
|stat_text                               = Supported Crossbow Skills deal 1% more Damage for
each bolt Reloaded by that skill in the past 6 seconds
|level1                                  = 1
|release_version                         = 0.1.0
}}

Fresh Clip is a support gem.

__TOC__

## Skill functions and interactions
* Any effect that causes the visible bolt counter on the supported skill to increase will contribute to Fresh Clip. For example, Auto Reload and Emergency Reload will provide damage, but 'chance to not consume a bolt' from Ammo Conservation I or Rampart Raptor will not.
* Reloading while the skill is still partially loaded will only count the missing bolts.
* The effect of Fresh Clip is not capped by the skill's maximum bolts. Multiple full reloads within 6 seconds can contribute simultaneously.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Has been renamed to Fresh Clip.
* It now grants Supported Crossbow Skills deal 1% more Damage for each bolt Reloaded by that skill in the past 8 seconds (previously 6 seconds).
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Fresh Clip" renamed to "Fresh Clip I"
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
