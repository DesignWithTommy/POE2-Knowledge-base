# Charge Inhibitor
source: https://www.poe2wiki.net/wiki/Charge_Inhibitor
last_edit: 2026-12-09T14:41:31Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Dexterity support gems, Spell support gems

{{Item
|rarity_id                               = normal
|name                                    = Charge Inhibitor
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemInhibitor
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Spell
|gem_tier                                = 2
|skill_id                                = SupportChargeInhibitionPlayer
|support_gem_category                    = Charge Inhibitor
|gem_description                         = Supports any Skill you use or Trigger yourself. Supported Skills cannot consume Charges or Infusion by any means. Cannot Support Skills which require Charges or Infusion to be used.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = cannot_consume_infusions
|static_stat1_value                      = 1
|static_stat2_id                         = cannot_consume_power_frenzy_endurance_charges
|static_stat2_value                      = 1
|static_stat3_id                         = support_inhibitor_damage_+%_final_per_charge_type_or_infusion_type
|static_stat3_value                      = 4
|stat_text                               = Supported Skills cannot consume Infusions
Supported Skills cannot consume Charges
Supported Skills deal 4% more Damage per different type of Charge or Infusion on you
|level1                                  = 1
|release_version                         = 0.2.0e
}}

Charge Inhibitor is a support gem.

__TOC__

## Skill functions and interactions
The main mechanical purpose of this support is to allow you to choose which of your skills consumes your limited charges/infusions by disabling consumption with Inhibitor.

There are three different types of Infusion (Fire, Cold, and Lightning) and three Charges (Endurance, Frenzy, Power) so the maximum effect is only 24% more damage. Most builds only use a few or none.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inhibitor: Has been reworked, and has been renamed to Charge Inhibitor.
* It now Supports any Skill you use or Trigger yourself, causing them to deal more Damage if you have a Charge, but prevents them from consuming Charges.
}}
{{Version history table row|0.2.0e|
* We have added a support gem called Inhibitor that prevents charges being consumed but increases the damage of the supported skill by 4% for each type of charge you have. Inhibitor is offered at uncut support tier 2+.
}}
{{Version history table end}}

{{Navbox Skills}}
