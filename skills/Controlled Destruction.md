# Controlled Destruction
source: https://www.poe2wiki.net/wiki/Controlled_Destruction
last_edit: 2026-12-09T14:24:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Controlled Destruction
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemControlledDestruction
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell
|gem_tier                                = 1
|skill_id                                = SupportControlledDestructionPlayer
|support_gem_category                    = Controlled Destruction
|gem_description                         = Supports Spells that Hit enemies, boosting their damage but preventing them from dealing Critical Hits.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_controlled_destruction_spell_damage_+%_final
|static_stat1_value                      = 25
|static_stat2_id                         = global_cannot_crit
|static_stat2_value                      = 1
|stat_text                               = Supported Spells deal 25% more Hit Damage
Supported Skills cannot deal Critical Hits
|level1                                  = 1
|release_version                         = 0.1.0
}}

Controlled Destruction is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Supported Spells deal 30% More Hit Damage (previously 25%).
}}
{{Version history table row|0.3.0|
* Removed "Critical" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0|
* Controlled Destruction and Extraction Supports now correctly are not socketable into Skills which had Secondary damaging hits, but no Spell damage hits. These supports were never scaling damage of these skills, and were just incorrectly socketable.
* Controlled Destruction now has Supported Skills deal 25% more Hit Damage (previously 30%). The description has been updated, but the functionality remains the same.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki=Controlled Destruction Support}}
