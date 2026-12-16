# Fiery Death
source: https://www.poe2wiki.net/wiki/Fiery_Death
last_edit: 2026-12-09T16:20:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Intelligence support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Fiery Death
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemFieryDeath
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Fire
|gem_tier                                = 2
|skill_id                                = SupportFieryDeathPlayer
|additional_skill_ids                    = TriggeredFieryDeathPlayer
|support_gem_category                    = Fiery Death
|gem_description                         = Supports any skill that Hits enemies, causing enemies it Ignites to have a chance to explode on death.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = chance_to_trigger_fiery_death_on_ignited_enemy_death_%
|static_stat1_value                      = 60
|stat_text                               = Enemies Ignited by Supported Skills have 60% chance to
explode on death
|level1                                  = True
|release_version                         = 0.1.0
}}

Fiery Death is a support gem.

__TOC__

## Skill functions and interactions
* This effect doesn't propagate itself: enemies ignited by a Fiery Death explosion cannot trigger this effect again on their death.
* Minion Skills: supporting a minion skill (like Skeletal Arsonist or Raging Spirits) with this doesn't seem to do anything. Enemies ignited by their attacks still do not explode. 
* Fire Exposure: Ignites inflicted by Fiery Death explosions benefit from Fire Exposure support when they're socketed in the same gem.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.2.0g|
* Added "AoE" gem tag.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Fiery Death's explosion now specifies its radius.
* Fixed a bug where Fiery Death's explosion was not considered as a triggered skill (and therefore could be supported by some supports that don't apply to triggered skills).
}}
{{Version history table row|0.1.0f|
* Fixed a client crash that could occur with Fiery Death Support in party-play.
}}
{{Version history table row|0.1.0d|
* Updated the description on Fiery Death Support to clarify that the Supported Skill does not need to kill the ignited enemy itself.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
