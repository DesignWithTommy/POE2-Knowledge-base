# Catalysing Elements
source: https://www.poe2wiki.net/wiki/Catalysing_Elements
last_edit: 2026-12-09T17:24:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Cold support gems, Fire support gems, Intelligence support gems, Lightning support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Catalysing Elements
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemCatalysingElements
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Lightning, Cold, Fire
|gem_tier                                = 5
|skill_id                                = SupportCatalysingElementsPlayer
|additional_skill_ids                    = TriggeredCatalysingDischargePlayer
|support_gem_category                    = Elemental Discharge
|gem_description                         = Supports Skills which are boosted by Elemental Ground Surfaces, Triggering Catalysing Discharge of the corresponding type when they are boosted by an allied Elemental Ground Surface.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_catalysing_elements_triggers_elemental_discharge
|static_stat1_value                      = 1
|stat_text                               = Supported Skills Trigger Catalysing Discharge when boosted by an Elemental Ground Surface
|level1                                  = True
|release_version                         = 0.4.0
}}

Catalysing Elements is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Triggered skill now has a cooldown of 0.5 seconds at all levels (previously 1 second),  and now deals 25% more damage at level 1 and has greater damage growth at subsequent levels.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
