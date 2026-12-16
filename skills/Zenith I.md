# Zenith I
source: https://www.poe2wiki.net/wiki/Zenith_I
last_edit: 2026-06-01T17:41:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Zenith I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemZenith
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell
|gem_tier                                = 1
|skill_id                                = SupportZenithPlayer
|support_gem_category                    = Zenith
|gem_description                         = Supports Spell Skills. Supported Skills deal more damage while you are above 90% of your Maximum Mana. Does not modify Skills used by Minions.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_spell_damage_+%_final_while_above_90%_maximum_mana
|static_stat1_value                      = 30
|stat_text                               = Supported Spells deal 30% more Damage while you are above 90% of your Maximum Mana
|level1                                  = 1
|release_version                         = 0.2.0
}}

Zenith I is a support gem.

__TOC__

## Skill functions and interactions
The damage multiplier cares about current mana when the spell hits, not when the spell is cast.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Zenith" renamed to "Zenith I"
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
