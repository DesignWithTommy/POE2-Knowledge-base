# Elemental Discharge
source: https://www.poe2wiki.net/wiki/Elemental_Discharge
last_edit: 2026-12-09T16:17:11Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Cold support gems, Fire support gems, Intelligence support gems, Lightning support gems, Payoff support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Elemental Discharge
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemElementalDischarge
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Lightning, Cold, Fire, Payoff
|gem_tier                                = 3
|skill_id                                = SupportElementalDischargePlayer
|additional_skill_ids                    = TriggeredElementalDischargePlayer
|support_gem_category                    = Elemental Discharge
|gem_description                         = Supports any Spell that Hits enemies, causing it to consume Elemental Ailments on hit to trigger an Elemental Discharge. Cannot support the skills of Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = active_skill_never_freeze_shock_ignite
|static_stat1_value                      = 1
|static_stat2_id                         = consume_ignite_freeze_shock_on_hit_to_trigger_elemental_discharge
|static_stat2_value                      = 1
|stat_text                               = {{c|gem|Support}}
Supported Skills Cannot inflict Freeze, Shock or Ignite
Supported Skills Consume Freeze, Shock and Ignite on hit to trigger Elemental Discharge

{{c|gem|Elemental Discharge}}
{{c|gemproperty|Cooldown Time:}} {{c|value|1.00s}}
{{c|gemproperty|Cast Time:}} {{c|value|1.00s}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|10.00%}}
Consuming Freeze deals 80% to 120% of
your Intelligence as Cold Damage
Consuming Ignite deals 40% to 60% of
your Intelligence as Fire Damage
Consuming Shock deals 1% to 120% of
your Intelligence as Lightning Damage
Discharge radius is 2 metres
|level1                                  = True
|release_version                         = 0.1.0
}}

Elemental Discharge is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer deals Damage based off a percentage of your Intelligence, it now has Spell Damage scaling based on the level of the gem it supports.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.2.0g|
* Added "AoE" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Increased Elemental Discharge cold damage to "80% to 120%", fire damage to "40% to 60%" and lightning damage to "1% to 120%" (previously "35% to 55%", "30% to 50%" and "1% to 80%" respectively).{{undocumented}}
* Added "Trigger" gem tag.{{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
