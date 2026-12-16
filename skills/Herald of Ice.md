# Herald of Ice
source: https://www.poe2wiki.net/wiki/Herald_of_Ice
last_edit: 2026-12-06T23:47:07Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Buff skill gems, Cold skill gems, Herald skill gems, Item tables without results, Pages with broken item links, Payoff skill gems, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Herald of Ice
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemHeraldOfIce
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 50
|intelligence_percent                    = 50
|gem_tags                                = Buff, Attack, Persistent, AoE, Cold, Herald, Payoff
|gem_tier                                = 4
|skill_id                                = HeraldOfIcePlayer
|gem_description                         = While active, Shattering an enemy with a non-Herald Attack Hit will cause an icy explosion that deals Attack damage to surrounding enemies.
|active_skill_name                       = Herald of Ice
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Bow, Flail, Crossbow, Talisman
|equipment_requirement                   = Any Martial Weapon
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Explosion radius is (0.02-0.4) metres
|quality_type1_breakpoints               = 5.0
|quality_type1_stat1_id                  = active_skill_base_area_of_effect_radius
|quality_type1_stat1_value               = 200
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = display_statset_no_hit_damage
|static_stat2_value                      = 1
|static_stat3_id                         = display_herald_of_ice_behaviour
|static_stat3_value                      = 1
|stat_text                               = Enemies you Shatter explode
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_intelligence_requirement         = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 0
|level2_intelligence_requirement         = 0
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 9
|level3_intelligence_requirement         = 9
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 13
|level4_intelligence_requirement         = 13
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 17
|level5_intelligence_requirement         = 17
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 20
|level6_intelligence_requirement         = 20
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 24
|level7_intelligence_requirement         = 24
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 28
|level8_intelligence_requirement         = 28
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 32
|level9_intelligence_requirement         = 32
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 37
|level10_intelligence_requirement        = 37
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 41
|level11_intelligence_requirement        = 41
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 46
|level12_intelligence_requirement        = 46
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 51
|level13_intelligence_requirement        = 51
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 57
|level14_intelligence_requirement        = 57
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 62
|level15_intelligence_requirement        = 62
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 64
|level16_intelligence_requirement        = 64
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 70
|level17_intelligence_requirement        = 70
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 75
|level18_intelligence_requirement        = 75
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 80
|level19_intelligence_requirement        = 80
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 86
|level20_intelligence_requirement        = 86
|skill_icon                              = Herald of Ice
|release_version                         = 0.1.0
}}

Herald of Ice is a persistent herald buff skill. While under the effects of the buff, shattering an enemy with an attack will create an icy explosion that deals cold damage in an area. This area damage cannot itself inflict freeze buildup.

## Skill functions and interactions
Several passive skills grant increased damage while under the effects of a herald buff. Polcirkeln and Sculpted Suffering cause other effects to be able to shatter, although "the on-kill effects of Herald skills can no longer trigger from kills caused by Herald skills" as of 0.2.0.

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Cold Attunement
|t1_2 = Precision I
|t2_1 = Blind I
|t2_2 = Overreach
|t3_1 = Cannibalism I
|t3_2 = Deadly Herald
|t4_1 = Bounty II
|t4_2 = Cannibalism II
|t5_1 = Blind II
|t5_2 = Cold Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Herald Skills with Attack Hits now properly state their hits cannot be evaded. This is not a functional change, just a descriptive one.
* Herald of Ice's Explosion Radius is now 1.6 metres (previously 1.8).
* The on-kill effects of Herald skills can no longer trigger from kills caused by Herald skills.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Herald of Ice was still exploding shattered enemies when the gem was set to be used with your currently inactive weapon set.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
{{Navbox Skills}}
