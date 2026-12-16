# Blasphemy
source: https://www.poe2wiki.net/wiki/Blasphemy
last_edit: 2026-11-01T05:00:49Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE meta gems, Aura meta gems, Base items, Buff meta gems, Intelligence meta gems, Item tables without results, Persistent meta gems

{{Item
|rarity_id                               = normal
|name                                    = Blasphemy
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemBlasphemy
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|intelligence_percent                    = 100
|gem_tags                                = Buff, Persistent, AoE, Aura, Meta
|gem_tier                                = 8
|skill_id                                = BlasphemyPlayer
|additional_skill_ids                    = SupportBlasphemyPlayer
|gem_description                         = Turn socketed Curse skills into vile Auras, applying their effects to all nearby enemies.
|active_skill_name                       = Blasphemy
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% increased Reservation Efficiency
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = base_reservation_efficiency_+%
|quality_type1_stat1_value               = 500
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = curse_apply_as_aura
|static_stat2_value                      = 1
|static_stat3_id                         = blasphemy_base_spirit_reservation_per_socketed_curse
|static_stat3_value                      = 60
|stat_text                               = Socketed Curse Skills apply in an Aura around you
Reserves 60 Spirit per socketed Curse
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|release_version                         = 0.1.0
}}

Blasphemy is a persistent buff Meta skill that turns socketed curse skills into a aura that applies the curse to nearby enemies.

## Skill functions and interactions
Curses linked to Blasphemy do not have an Activation Delay and apply immediately and without duration to enemies within the curse aura's area of effect, until the target either becomes untargetable or moves out of the curse aura's AoE.

As Blasphemy curses do not have a duration, they cannot be detonated by Hexblast.

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Clarity I
|t1_2 = Magnified Area I
|t2_1 = Herbalism I
|t2_2 = Mysticism I
|t3_1 = Magnified Area II
|t3_2 = Strong Hearted
|t4_1 = Clarity II
|t4_2 = Herbalism II
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Reservation Skills that had reduced Reservation with Quality now have increased Reservation Efficiency with Quality instead.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
