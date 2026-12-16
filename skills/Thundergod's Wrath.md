# Thundergod's Wrath
source: https://www.poe2wiki.net/wiki/Thundergod%27s_Wrath
last_edit: 2025-12-14T20:59:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff meta gems, Item granted skills, Item tables without results, Lightning meta gems, Persistent meta gems, Trigger meta gems

{{Item
|rarity_id                               = normal
|name                                    = Thundergod's Wrath
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemLightningSpellOnHit
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|strength_percent                        = 50
|intelligence_percent                    = 50
|gem_tags                                = Buff, Persistent, Trigger, Lightning, Meta
|gem_tier                                = 0
|skill_id                                = MetaCastLightningSpellOnHitPlayer
|additional_skill_ids                    = SupportMetaCastLightningSpellOnHitPlayer
|gem_description                         = While active, gains Energy when you Hit enemies with Melee Attacks and triggers socketed Lightning spells on reaching maximum Energy.
|active_skill_name                       = Thundergod's Wrath
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.75-15)% increased Energy gained
|quality_type1_breakpoints               = 1.3333333333333333
|quality_type1_stat1_id                  = energy_generated_+%
|quality_type1_stat1_value               = 750
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = generic_ongoing_trigger_maximum_energy_is_total_of_socketed_skills
|static_stat2_value                      = 1
|static_stat3_id                         = skill_desired_amount_override
|static_stat3_value                      = 1
|static_stat4_id                         = cast_lightning_spell_on_hit_gain_X_centienergy_per_monster_power_on_hit
|static_stat4_value                      = 300
|static_stat5_id                         = generic_ongoing_trigger_triggers_at_maximum_energy
|static_stat5_value                      = 1
|stat_text                               = Gains 3 Energy per Power of enemies you Hit with Melee Attacks, modified by the percentage of the enemy's Ailment Threshold the Hit will deal
(0-57)% increased Energy gained
Can only socket Lightning Spells
Triggers all Socketed Spells and loses all Energy on reaching maximum Energy

Supported Skills deal (10-200)% increased Damage
Supported Skills Cost nothing
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_intelligence_requirement         = 0
|level1_stat_text                        = Supported Skills deal 10% increased Damage
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_intelligence_requirement         = 0
|level2_stat_text                        = 3% increased Energy gained
Supported Skills deal 20% increased Damage
|level2_stat1_id                         = energy_generated_+%
|level2_stat1_value                      = 3
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_intelligence_requirement         = 9
|level3_stat_text                        = 6% increased Energy gained
Supported Skills deal 30% increased Damage
|level3_stat1_id                         = energy_generated_+%
|level3_stat1_value                      = 6
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_intelligence_requirement         = 13
|level4_stat_text                        = 9% increased Energy gained
Supported Skills deal 40% increased Damage
|level4_stat1_id                         = energy_generated_+%
|level4_stat1_value                      = 9
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_intelligence_requirement         = 17
|level5_stat_text                        = 12% increased Energy gained
Supported Skills deal 50% increased Damage
|level5_stat1_id                         = energy_generated_+%
|level5_stat1_value                      = 12
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_intelligence_requirement         = 20
|level6_stat_text                        = 15% increased Energy gained
Supported Skills deal 60% increased Damage
|level6_stat1_id                         = energy_generated_+%
|level6_stat1_value                      = 15
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_intelligence_requirement         = 24
|level7_stat_text                        = 18% increased Energy gained
Supported Skills deal 70% increased Damage
|level7_stat1_id                         = energy_generated_+%
|level7_stat1_value                      = 18
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_intelligence_requirement         = 28
|level8_stat_text                        = 21% increased Energy gained
Supported Skills deal 80% increased Damage
|level8_stat1_id                         = energy_generated_+%
|level8_stat1_value                      = 21
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_intelligence_requirement         = 32
|level9_stat_text                        = 24% increased Energy gained
Supported Skills deal 90% increased Damage
|level9_stat1_id                         = energy_generated_+%
|level9_stat1_value                      = 24
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_intelligence_requirement        = 37
|level10_stat_text                       = 27% increased Energy gained
Supported Skills deal 100% increased Damage
|level10_stat1_id                        = energy_generated_+%
|level10_stat1_value                     = 27
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_intelligence_requirement        = 41
|level11_stat_text                       = 30% increased Energy gained
Supported Skills deal 110% increased Damage
|level11_stat1_id                        = energy_generated_+%
|level11_stat1_value                     = 30
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_intelligence_requirement        = 46
|level12_stat_text                       = 33% increased Energy gained
Supported Skills deal 120% increased Damage
|level12_stat1_id                        = energy_generated_+%
|level12_stat1_value                     = 33
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_intelligence_requirement        = 51
|level13_stat_text                       = 36% increased Energy gained
Supported Skills deal 130% increased Damage
|level13_stat1_id                        = energy_generated_+%
|level13_stat1_value                     = 36
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_intelligence_requirement        = 57
|level14_stat_text                       = 39% increased Energy gained
Supported Skills deal 140% increased Damage
|level14_stat1_id                        = energy_generated_+%
|level14_stat1_value                     = 39
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_intelligence_requirement        = 62
|level15_stat_text                       = 42% increased Energy gained
Supported Skills deal 150% increased Damage
|level15_stat1_id                        = energy_generated_+%
|level15_stat1_value                     = 42
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_intelligence_requirement        = 64
|level16_stat_text                       = 45% increased Energy gained
Supported Skills deal 160% increased Damage
|level16_stat1_id                        = energy_generated_+%
|level16_stat1_value                     = 45
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_intelligence_requirement        = 70
|level17_stat_text                       = 48% increased Energy gained
Supported Skills deal 170% increased Damage
|level17_stat1_id                        = energy_generated_+%
|level17_stat1_value                     = 48
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_intelligence_requirement        = 75
|level18_stat_text                       = 51% increased Energy gained
Supported Skills deal 180% increased Damage
|level18_stat1_id                        = energy_generated_+%
|level18_stat1_value                     = 51
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_intelligence_requirement        = 80
|level19_stat_text                       = 54% increased Energy gained
Supported Skills deal 190% increased Damage
|level19_stat1_id                        = energy_generated_+%
|level19_stat1_value                     = 54
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_intelligence_requirement        = 86
|level20_stat_text                       = 57% increased Energy gained
Supported Skills deal 200% increased Damage
|level20_stat1_id                        = energy_generated_+%
|level20_stat1_value                     = 57
|inventory_icon                          = Item
|drop_enabled                            = false
|drop_text                               = Granted as an inherent skill from Mjölner.
|release_version                         = 0.2.0
}}

Thundergod's Wrath is a persistent buff Meta skill granted by Mjölner. The skill gains Energy whenever the user deals a hit with a melee attack. Upon reaching maximum energy, the energy is consumed to trigger the socketed Lightning spells.

## Skill functions and interactions
### List of skill gems that can triggered
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Active Skill Gem"
   AND skill_gems.gem_tier > 0
   AND skill_gems.gem_tags HOLDS "Lightning" 
   AND skill_gems.gem_tags HOLDS "Spell"
   AND NOT (gem_description LIKE "%triggered%")
   AND NOT skill_gems.gem_tags HOLDS "Support"
   AND NOT skill_gems.gem_tags HOLDS "Aura"
   AND NOT skill_gems.gem_tags HOLDS "Herald"
   AND NOT skill_gems.gem_tags HOLDS "Channelling"
   AND NOT skill_gems.gem_tags HOLDS "Mine"
   AND NOT skill_gems.gem_tags HOLDS "Trap"
|orderBy=skill_gems.gem_tier
}}

## Gem level progression
{{Skill progression
|c1_abbr              = Energy
Gained
  |c1_header          = x% increased Energy gained
  |c1_pattern_extract = (%d+)%% increased Energy gained
  |c1_pattern_value   = %d%%
|c2_abbr              = Increased
Damage
  |c2_header          = Supported Skills deal x% increased Damage
  |c2_pattern_extract = Supported Skills deal (%d+)%% increased Damage
  |c2_pattern_value   = %d%%
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Clarity I
|t1_2 = Vitality I
|t2_1 = Boundless Energy I
|t2_2 = Mysticism I
|t3_1 = Energy Retention
|t3_2 = Fluke
|t4_1 = Boundless Energy II
|t4_2 = Vitality II
|t5_1 = Lightning Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.1|
* The Lightning Spell on Melee Hit Meta Skill granted by Mjölner has been renamed to Thundergod's Wrath. It now causes Triggered Spells to cost no Mana and grants them a level-dependent amount of increased damage, up to 200% at Skill level 20.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
