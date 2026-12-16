# Hourglass
source: https://www.poe2wiki.net/wiki/Hourglass
last_edit: 2026-06-01T17:37:12Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Hourglass
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemHourglass
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support
|gem_tier                                = 1
|skill_id                                = SupportHourglassPlayer
|support_gem_category                    = Grants Cooldown
|gem_description                         = Supports any damaging skill that you use yourself, causing it to deal significantly more damage but gain a long cooldown. Cannot support Skills which already have a cooldown.
|static_cost_multiplier                  = 100
|static_stored_uses                      = 1
|static_cooldown                         = 10
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_hourglass_damage_+%_final
|static_stat1_value                      = 30
|static_stat2_id                         = support_hourglass_display_cooldown_time_ms
|static_stat2_value                      = 10000
|stat_text                               = Supported Skills deal 30% more Damage
Supported Skills have a Cooldown of 10 seconds
|level1                                  = 1
|release_version                         = 0.1.0
}}

Hourglass is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Updated the wording for Support Gems which add a Cooldown to Supported Skills. This has not resulted in a change in functionality with the exception of Expanse Support, which incorrectly had a 6 second Cooldown when it stated 8 seconds. It now correctly has an 8 second Cooldown.
}}
{{Version history table row|0.2.0|
* Hourglass now causes Supported Skills to deal 30% more Damage (previously 40%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
