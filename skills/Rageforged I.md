# Rageforged I
source: https://www.poe2wiki.net/wiki/Rageforged_I
last_edit: 2026-06-01T17:35:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems

{{Item
|rarity_id                               = normal
|name                                    = Rageforged I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemRageforged
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support
|gem_tier                                = 4
|skill_id                                = SupportRageforgedPlayer
|support_gem_category                    = Rageforged
|gem_description                         = Supports any damaging skill that you use or Trigger yourself, causing it to spend Rage to deal more damage. If you don't have enough Rage to spend, the damage bonus will not apply.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_rageforged_consumes_X_rage_to_enrage_skill_use
|static_stat1_value                      = 10
|static_stat2_id                         = support_rageforged_enraged_damage_+%_final
|static_stat2_value                      = 35
|stat_text                               = Supported Skills spend 10 Rage if possible to
deal 35% more Damage
|level1                                  = 1
|release_version                         = 0.1.0
}}

Rageforged I is a support gem.

__TOC__

## Skill functions and interactions
If socketed into a skill with another support gem that grants a skill (e.g. Brambleslam), both the skill gem and the skill from the support will spend rage.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Enraged Warcry and Rageforged Supports are now treated as spending Rage.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Rageforged" renamed to "Rageforged I"
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
