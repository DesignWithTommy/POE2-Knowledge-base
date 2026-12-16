# Fan The Flames II
source: https://www.poe2wiki.net/wiki/Fan_The_Flames_II
last_edit: 2026-12-09T17:25:33Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Fire support gems, Strength support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Fan The Flames II
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemFanTheFlamesTwo
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Trigger, Fire
|gem_tier                                = 4
|skill_id                                = SupportFanTheFlamesPlayerTwo
|additional_skill_ids                    = TriggeredFanTheFlamesPlayerTwo
|support_gem_category                    = Fan The Flames
|gem_description                         = Supports Wind Skills which Hit enemies. Hits with Supported Skills against Ignited enemies Trigger a fiery explosion, dealing damage to that enemy and enemies in a cone behind them. The explosion Spreads the initial enemy's Ignite to other enemies Hit.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_fan_the_flames_trigger_explosion_on_hit_vs_ignited_enemies
|static_stat1_value                      = 1
|stat_text                               = Trigger Fan the Flames when Hitting an Ignited enemy with Supported Skills
|level1                                  = True
|inventory_icon                          = Fan The Flames I
|release_version                         = 0.4.0
}}

Fan The Flames II is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 10 cooldown charges (previously 5), and gains a cooldown charge every 0.2 seconds (previously 0.5).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
