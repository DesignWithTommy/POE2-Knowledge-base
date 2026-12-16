# Muster
source: https://www.poe2wiki.net/wiki/Muster
last_edit: 2026-12-09T14:44:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Minion support gems

{{Item
|rarity_id                               = normal
|name                                    = Muster
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemMuster
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion
|gem_tier                                = 3
|skill_id                                = SupportMusterPlayer
|support_gem_category                    = Muster
|gem_description                         = Supports Skills which summon Minions. Supported Minions deal more Damage the more different kinds of Reviving Minions you have summoned.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_varied_troops_damage_+%_final_per_different_persistent_ominion
|static_stat1_value                      = 7
|stat_text                               = Supported Minions deal 7% more damage for each different type of Reviving Minion you have summoned
|level1                                  = 1
|release_version                         = 0.2.0
}}

Muster is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer grants Supported Minions deal 7% more Damage for each different type of Reviving Minion you have summoned.
* It instead now grants Supported Undead Minions deal 7% more Damage for each different type of Undead Reviving Minion you have summoned.
}}
{{Version history table row|0.3.0|
* Clarified the wording of Muster Support to refer specifically to the number of different reviving minions you have. This is not a functional change.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
