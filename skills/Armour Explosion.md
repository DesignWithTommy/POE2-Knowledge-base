# Armour Explosion
source: https://www.poe2wiki.net/wiki/Armour_Explosion
last_edit: 2026-12-09T16:01:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Fire support gems, Payoff support gems, Strength support gems, Trigger support gems, Warcry support gems

{{Item
|rarity_id                               = normal
|name                                    = Armour Explosion
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemArmourExplosion
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, Warcry, AoE, Trigger, Fire, Payoff
|gem_tier                                = 1
|skill_id                                = SupportArmourExplosionPlayer
|additional_skill_ids                    = ArmourExplosionPlayer
|support_gem_category                    = Armour Explosion
|gem_description                         = Supports Attacks and Warcries, causing them to trigger a Fiery explosion when they Fully Break an enemy's Armour.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_armour_explosion
|static_stat1_value                      = 1
|stat_text                               = Supported Skills trigger an Explosion when they Fully Break an enemy's Armour
|level1                                  = True
|release_version                         = 0.1.0
}}

Armour Explosion is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now deals 75-365% Attack Damage at levels 1-20, copying its parent Gem level (previously 30% of default Attack Damage), and now has an Explosion radius of 1.6 metres (previously 1.4).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Armour Explosion is now supportable by cooldown supports.
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
}}
{{Version history table row|0.1.0e|
* Fixed a bug where the Explosion from the Armour Explosion Support could explode inanimate objects.
* Fixed a bug where the Explosion from the Armour Explosion Support could trigger itself recursively.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
