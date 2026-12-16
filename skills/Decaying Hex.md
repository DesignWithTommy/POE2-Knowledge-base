# Decaying Hex
source: https://www.poe2wiki.net/wiki/Decaying_Hex
last_edit: 2026-12-09T16:33:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Base items, Chaos support gems, Curse support gems, Duration support gems, Intelligence support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Decaying Hex
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDecayingHex
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Trigger, Chaos, Duration, Curse
|gem_tier                                = 3
|skill_id                                = SupportDecayingHexPlayer
|support_gem_category                    = Decaying Hex
|gem_description                         = Supports Curse skills. Supported skill Trigger Profane Decay on each target they curse to inflict a damaging Debuff.
|static_cost_multiplier                  = 130
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_decaying_hex_base_chaos_damage_per_minute_as_%_of_intelligence_for_8_seconds
|static_stat1_value                      = 6000
|stat_text                               = {{c|gem|Support}}
Supported Skills trigger Profane Decay on each target Cursed

{{c|gem|Profane Decay}}
{{c|gemproperty|Level:}} {{c|value|(1-20)
This Skill will copy the Level of the Gem it is Socketed in}}
{{c|gemproperty|Cost:}} {{c|value|0 Mana}}
{{c|gemproperty|Cast Time:}} {{c|value|1.00 sec}}
{{c|gemdesc|Inflicts Decay on the target, dealing Chaos Damage over time}}
Decay deals {{c|value|(5.9-287)}} Chaos damage per second
Decay duration is {{c|value|8}} seconds
|level1                                  = True
|release_version                         = 0.1.0
}}

Decaying Hex is a support gem.

__TOC__

## Skill functions and interactions
Decay is a damaging debuff that deals chaos damage over time. It is not a skill or ailment, and it is not a skill effect for the purpose of modifiers to Skill Effect Duration.

Decaying Hex scales with modifiers related to chaos damage and curse modifiers, but does not currently reflect this in the tooltip. It does not currently scale with curse duration.{{Bug}}

Curses socketed in the Blasphemy meta gem that are supported by Decaying Hex do not apply the Decay debuff.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Profane Decay now instead applies a non-damaging Debuff that inflicts Decay over Time (previously dealt Chaos Damage over Time).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.5.0|
* Decaying Hex: No longer causes the supported Curse to inflict Decay, instead it triggers a skill which inflicts Decay, scaled by the level of the gem it is socketed into.
}}
{{Version history table row|0.2.0|
* The Decay debuff from Decaying Hex Support now uses a more appropriate visual effect and displays below the enemy's life bar.
* Decaying Hex now causes Supported Skills to inflict Decay, dealing 100% of Intelligence as Chaos damage per second for 8 seconds (previously 60%).
}}
{{Version history table row|0.1.0e|
* The Decaying Hex Support now deals 60% of Intelligence as Chaos Damage per Second (from 30%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
