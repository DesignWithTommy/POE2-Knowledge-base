# Tawhoa's Tending
source: https://www.poe2wiki.net/wiki/Tawhoa%27s_Tending
last_edit: 2026-12-09T16:39:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Lineage support gems, Physical support gems, Strength support gems, Totem support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Tawhoa's Tending
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 65
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemHardyTotemsThree
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|required_level                          = 65
|strength_percent                        = 100
|gem_tags                                = Support, Lineage, Totem, AoE, Trigger, Physical
|gem_tier                                = 0
|skill_id                                = SupportHardyTotemsPlayerThree
|additional_skill_ids                    = TriggeredSplinterExplosionHardyTotems
|support_gem_category                    = Hardy Totems
|flavour_text                            = A scavenging warrior found Tawhoa meditating in a grove.
"There is only so much jade in this world," intoned the god.
"Take my gift to your tribe. Ironwood will grow for all time." 
|gem_description                         = Supports Skills which create Totems, causing those Totems to have more Life. Totems created by Supported Skills explode on death, dealing Physical damage based on their Life.
|static_cost_multiplier                  = 110
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_totem_life_+%_final
|static_stat1_value                      = 25
|static_stat2_id                         = support_hardy_totems_trigger_splinter_explosion_on_death_chance_%
|static_stat2_value                      = 100
|stat_text                               = {{c|gem|Support}}
Totems created by Supported
Skills have 25% more maximum Life
Totems created by Supported Skills trigger Tawhoa's Vengeance on death

{{c|gem|Tawhoa's Vengeance}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|5.00%}}
{{c|gemdesc|Deal Physical Damage in an area, based on Totem Life.}}
Expliosion radius is 3 meters
Explosion deal base Physical Damage equal to 10% of Totem's maximum Life
|level1                                  = True
|drop_text                               = Drops from Anomaly boss Manoki, the Chosen in The Jade Isles.
|release_version                         = 0.3.0
}}

Tawhoa's Tending is a lineage support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Tawhoa's Tending now grants Totems created by Supported Skills have 25% More Life (previously 50%) and now Tawhoa's Vengeance's Explosion deals base Physical Damage equal to 20% of Totem's Maximum Life (previously 10%).
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
