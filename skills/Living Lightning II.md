# Living Lightning II
source: https://www.poe2wiki.net/wiki/Living_Lightning_II
last_edit: 2026-12-09T17:26:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Intelligence support gems, Lightning support gems, Minion support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Living Lightning II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemLivingLightningTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion, Trigger, Lightning, Duration
|gem_tier                                = 4
|skill_id                                = SupportLivingLightningPlayerTwo
|additional_skill_ids                    = TriggeredLivingLightningPlayerTwo
|support_gem_category                    = Living Lightning
|gem_description                         = Supports Skills which cause Damaging Hits. Living Lightning Minions are created when dealing Lightning damage with Supported Skills - bundles of living electricity that target nearby enemies with Chaining Attacks. Enemies will not directly engage these Minions, and can pass through them. Does not modify skills used by Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = supported_skill_triggers_living_lightning_on_dealing_lightning_damage
|static_stat1_value                      = 1
|stat_text                               = Trigger Living Lightning on dealing Lightning Damage with Supported Skill

{{c|gem|Living Lightning}}
{{c|gemproperty|Cooldown Time:}} {{c|value|(0.20 s (5 Times))}}
Minions from this skill have 1% increased Attack Speed per 10 of your Dexterity
Minions from this skill have 1% increased Damage per 5 of your Strength
This Skill is Triggered on dealing Lightning Damage with Supported Skill
Creates 1 Minion
Level of Minions is based on Level of Triggering Skill
Minion duration is 30 seconds
Limit 8 Minions
Minions convert 100% of Physical damage to Lightning damage
Minions Attack every 0.14 seconds
Minions disperse after 3 Attacks
|level1                                  = True
|inventory_icon                          = Living Lightning I
|release_version                         = 0.3.0
}}

Living Lightning II is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
}}
{{Version history table row|0.5.0|
* No longer replaces minions when summoning a new one while already at maximum number of minions.
* Fixed a bug where Living Lightning II did not scale its level from the Gem it was Supporting.
}}
{{Version history table row|0.4.0|
* Living Lightning's Attacks now deal the same amount of damage for each Hit in the Chain (previously erroneously dealing less damage per subsequent Hit in the Chain).
* Living Lightning II now has a Cooldown count of 8 (previously 5).
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
