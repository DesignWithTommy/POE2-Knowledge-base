# Verglas
source: https://www.poe2wiki.net/wiki/Verglas
last_edit: 2026-09-21T15:42:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Cold support gems, Intelligence support gems

{{Item
|rarity_id                               = normal
|name                                    = Verglas
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemVerglas
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Cold
|gem_tier                                = 3
|skill_id                                = SupportVerglasPlayer
|support_gem_category                    = Verglas
|gem_description                         = Supports Skills you use yourself which can Hit Enemies. Supported Skills Gain a percentage of their Damage as Cold Damage when you destroy an Ice Crystal.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_crystalshatter_buff_damage_%_gained_as_extra_cold_per_2000_crystal_life
|static_stat1_value                      = 1
|static_stat2_id                         = support_crystalshatter_buff_duration
|static_stat2_value                      = 6000
|stat_text                               = Supported Skills gain 1% of Damage Gained as extra Cold Damage per two thousand maximum Life of the highest health Ice Crystal destroyed within the last 6 seconds.
|level1                                  = 1
|release_version                         = 0.2.0
}}

Verglas is a support gem.

__TOC__

## Skill functions and interactions
The health of all Ice Crystals destroyed in the last 6 seconds is noted.

Then the highest health is selected to calculate damage gain.

Supported skills now gain 1% of Damage Gained as extra Cold Damage per two thousand maximum Life selected.

(The wording here is different from in-game since the latter is simply outdated as of patch 0.55b .)

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
