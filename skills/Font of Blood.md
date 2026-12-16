# Font of Blood
source: https://www.poe2wiki.net/wiki/Font_of_Blood
last_edit: 2026-10-15T23:27:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Strength support gems, Totem support gems

{{Item
|rarity_id                               = normal
|name                                    = Font of Blood
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemFontofBlood
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Totem
|gem_tier                                = 2
|skill_id                                = SupportBloodFountainPlayer
|support_gem_category                    = Font
|gem_description                         = Supports Skills which create Totems. Totems created by supported Skills generate a Font of Blood which will Leech Life to Allies within it.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = allies_in_font_of_blood_radius_leech_%_of_my_physical_damage_as_life
|static_stat1_value                      = 12
|static_stat2_id                         = font_of_blood_radius
|static_stat2_value                      = 40
|stat_text                               = Totems created by Supported Skills create a Blood Font with a radius of 4 metres
Allies in Blood Fonts Leech Life equal to 12% of Physical Damage dealt by Supported Totem
|level1                                  = 1
|release_version                         = 0.1.0
}}

Font of Blood is a support gem.

__TOC__

## Skill functions and interactions
* Applies 12% of physical damage dealt by totems as Leech to nearby Allies.
* This works for physical damage from both Attack and Spell totems.
* The leech is shared among other nearby totems, leeching for each other, but not themselves.
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
