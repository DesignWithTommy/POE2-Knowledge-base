# Expanse
source: https://www.poe2wiki.net/wiki/Expanse
last_edit: 2026-12-09T14:34:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Expanse
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemExpanse
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, AoE
|gem_tier                                = 1
|skill_id                                = SupportExpansePlayer
|support_gem_category                    = Grants Cooldown
|gem_description                         = Supports any Skill that you use yourself, granting it significantly higher Area of Effect but causing it to gain a long cooldown. Cannot support Skills which already have a cooldown.
|static_cost_multiplier                  = 100
|static_stored_uses                      = 1
|static_cooldown                         = 8
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_skill_area_of_effect_+%
|static_stat1_value                      = 50
|static_stat2_id                         = support_hourglass_display_cooldown_time_ms
|static_stat2_value                      = 8000
|stat_text                               = Supported Skills have 50% increased Area of Effect
Supported Skills have a Cooldown of 8 seconds
|level1                                  = 1
|release_version                         = 0.1.0
}}

Expanse is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has Supported Skills have 100% increased Area of Effect (previously 50%).
* Additionally it now has the Increased Area of Effect Support Family.
* Existing characters may need to adjust their Support Gems if another Support in the Increased Area of Effect Family is socketed, due to it being an invalid Support Gem combination as result of this change.
}}
{{Version history table row|0.3.0|
* Updated the wording for Support Gems which add a Cooldown to Supported Skills. This has not resulted in a change in functionality with the exception of Expanse Support, which incorrectly had a 6 second Cooldown when it stated 8 seconds. It now correctly has an 8 second Cooldown.
}}
{{Version history table row|0.2.0|
* Expanse now causes Supported Skills to have +8 seconds to Cooldown (previously +6).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
