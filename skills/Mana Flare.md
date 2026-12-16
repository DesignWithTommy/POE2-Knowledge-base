# Mana Flare
source: https://www.poe2wiki.net/wiki/Mana_Flare
last_edit: 2026-12-09T17:25:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Intelligence support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Mana Flare
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemManaFlare
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Fire
|gem_tier                                = 2
|skill_id                                = SupportManaFlarePlayer
|additional_skill_ids                    = TriggeredManaFlarePlayer
|support_gem_category                    = Mana Flare
|gem_description                         = Supports any Spell that Hits enemies, causing it to trigger a Mana Flare on Critical Hit. The Mana Flare consumes your Mana to deal Fire damage. Cannot support the skills of Minions.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_trigger_mana_flare_on_crit
|static_stat1_value                      = 1
|stat_text                               = {{c|gem|Support}}
Supported Skills trigger Mana Flare on Critical Hit

{{c|gem|Mana Flare}}
{{c|gemproperty|Cooldown Time:}} {{c|value|1.00 sec}}
{{c|gemproperty|Cast Time:}} {{c|value|1.00 sec}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|7.00%}}
Consumes 25% of current Mana to deal that much Fire damage
Flare radius is 2 metres
|level1                                  = True
|release_version                         = 0.1.0
}}

Mana Flare is a support gem.

__TOC__

## Skill functions and interactions
This support triggers the skill of the same name on critical hit, dealing secondary Fire damage based off of the caster's available unreserved Mana. Supports that modify the base skill will also modify the secondary damage flash. This damage can Ignite.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now only supports Skills you use yourself.
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
}}
{{Version history table row|0.3.0|
* Removed "Critical" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0g|
* Added "AoE" gem tag. {{undocumented}}
}}
{{Version history table row|0.2.0|
* Mana Flare now has a Flare Radius of 2 Metres (previously 1.6), and now consumes 25% of current Mana to deal that much Fire damage (previously 20%).
* Added "Trigger" gem tag. {{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
