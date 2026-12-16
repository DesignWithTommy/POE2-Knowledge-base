# Battershout
source: https://www.poe2wiki.net/wiki/Battershout
last_edit: 2026-12-09T16:02:07Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Payoff support gems, Physical support gems, Strength support gems, Trigger support gems, Warcry support gems

{{Item
|rarity_id                               = normal
|name                                    = Battershout
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemBattershout
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Warcry, AoE, Trigger, Physical, Payoff
|gem_tier                                = 1
|skill_id                                = SupportBattershoutPlayer
|additional_skill_ids                    = TriggeredBattershoutExplosionPlayer
|support_gem_category                    = Battershout
|gem_description                         = Supports Warcry Skills. Supported Skills Consume Fully Broken Armour to trigger Physical Damage explosions on Enemies within their range but cannot themselves Break Armour. 
|static_cost_multiplier                  = 130
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = cannot_break_armour
|static_stat1_value                      = 1
|static_stat2_id                         = consume_armour_break_to_trigger_battershout_explosion
|static_stat2_value                      = 1
|stat_text                               = {{c|gem|Support}}
Supported Skills cannot Break Armour
Supported Skills Consume Fully Broken Armour on Enemies within range to Trigger Battershout

{{c|gem|Battershout}}
{{c|gemdesc|Deals Physical Area Damage based off of the Broken Armour of the target which this explosion was Triggered from.}}

+5% to Critical Hit Chance
50% more damage against Unique enemies
Cannot Break Armour
Explosion radius is 2 metres
Deals Physical Damage equal to 20% Broken Armour of the target Triggered from
Does not take into account Overbroken Armour
|level1                                  = True
|release_version                         = 0.2.0
}}

Battershout is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now also has a flat Physical Damage component that scales with the level of the socketed Skill gem, dealing 215 to 322 Physical Damage at level 20.
* Now has a Critical Hit Chance of 5% (previously none).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* Explosion now deals 50% more Damage against Unique Enemies.
}}
{{Version history table row|0.2.0g|
* Battershout's triggered explosion now counts as a Warcry skill.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
