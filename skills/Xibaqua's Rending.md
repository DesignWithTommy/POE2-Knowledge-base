# Xibaqua's Rending
source: https://www.poe2wiki.net/wiki/Xibaqua%27s_Rending
last_edit: 2026-12-09T16:20:33Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Fire support gems, Intelligence support gems, Lineage support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Xibaqua's Rending
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 65
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemXibaquasRending
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|required_level                          = 65
|intelligence_percent                    = 100
|gem_tags                                = Support, Lineage, AoE, Trigger, Fire
|gem_tier                                = 0
|skill_id                                = SupportXibaquasRendingPlayer
|additional_skill_ids                    = TriggeredXibaquasRendingPlayer
|support_gem_category                    = Xibaqua's Rending
|flavour_text                            = Born of the gods, his treachery was met with divine fury.
One by one, the gods reclaimed their flesh, until all that
remained was a droplet of pure light: the first Vaal.
|gem_description                         = Supports Skills that leap into the air, causing Corpses in the area you land to violently explode, damaging surrounding enemies.
|static_cost_multiplier                  = 115
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_vaal_lineage_trigger_detonate_on_landing
|static_stat1_value                      = 1
|stat_text                               = {{c|gem|Support}}
Supported Skills trigger Fiery Reclamation on landing

{{c|gem|Fiery Reclamation}}
{{c|gemdesc|Deals Fire damage in an area around the exploding Corpse based on its maximum Life.}}
Explosion deals base Fire Damage equal to 6% of the Corpse's Maximum Life
Explosion radius is 1.5 metres
Detonates Corpses in a radius of 3.5 metres
|level1                                  = True
|drop_text                               = Drops from Anomaly bosses Ytzara, Blood Oracle and Maztli, Flesh-Shaper in Sealed Vault.
|release_version                         = 0.4.0
}}

Xibaqua's Rending is a lineage support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Trivia
The flavour text for this item is derived from Demon Stitcher.

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Explosion deals base Fire Damage equal to 10% of the Corpse's Maximum Life (previously 6%), and now has a radius of 2 metres (previously 1.5)
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
