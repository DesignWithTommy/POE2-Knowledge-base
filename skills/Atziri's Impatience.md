# Atziri's Impatience
source: https://www.poe2wiki.net/wiki/Atziri%27s_Impatience
last_edit: 2026-06-29T03:04:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Lineage support gems

{{Item
|rarity_id                               = normal
|name                                    = Atziri's Impatience
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 65
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemAtzirisImpatience
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|required_level                          = 65
|dexterity_percent                       = 100
|gem_tags                                = Support, Lineage
|gem_tier                                = 0
|skill_id                                = SupportAtzirisImpatiencePlayer
|support_gem_category                    = Cooldown Recovery
|flavour_text                            = "Those who bored the Queen suffered an excessive punishment:
everyone they had ever known would be killed, effectively
erasing their life. So, no matter the cost... none kept her waiting."
|gem_description                         = Supports Skills you use yourself that have Cooldowns, dramatically increasing the rate at which those Cooldowns Recover, but causing you to lose Life, Mana, and Energy Shield when they are used. Cannot Support Meta Skills or Persistent Skills, or modify the Skills of Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = lose_%_of_life_es_and_mana_when_skill_is_used
|static_stat1_value                      = 25
|static_stat2_id                         = support_cooldown_reduction_cooldown_recovery_+%
|static_stat2_value                      = 100
|stat_text                               = Lose 25% of maximum Life, Mana, and Energy Shield when you use Supported Skills
Supported Skills have 100% increased cooldown recovery rate
|level1                                  = 1
|drop_text                               = Drops from Atziri's Vault in Atziri's Temple after defeating Atziri, the Red Queen.
|release_version                         = 0.4.0
}}

Atziri's Impatience is a lineage support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0b|
* Fixed a description issue with the Atziri's Impatience Lineage Support Gem where it did not describe that it can only support skills you use yourself.
}}
{{Version history table row|0.5.0|
* Can no longer support Persistent Skills.
* Fixed a bug where Skills that cost a percentage of maximum Energy Shield could not be used if you had no maximum Energy Shield.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
