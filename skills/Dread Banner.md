# Dread Banner
source: https://www.poe2wiki.net/wiki/Dread_Banner
last_edit: 2026-12-09T17:20:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Aura skill gems, Banner skill gems, Base items, Buff skill gems, Conditional skill gems, Duration skill gems, Item tables without results, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Dread Banner
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemDreadBanner
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|dexterity_percent                       = 50
|gem_tags                                = Banner, Buff, Persistent, AoE, Aura, Duration, Conditional
|gem_tier                                = 14
|skill_id                                = DreadBannerReservationPlayer
|additional_skill_ids                    = DreadBannerPlayer
|gem_description                         = While active, Attacking enemies builds Glory. When you have maximum Glory, you can place an inspiring Banner for a duration with an Aura that grants you and nearby Allies Elemental Ailment Threshold, Maximum Elemental Resistances and Flask charges.
|active_skill_name                       = Dread Banner
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% increased Reservation Efficiency
|quality_type1_breakpoints               = 2.0
|quality_type1_stat1_id                  = base_reservation_efficiency_+%
|quality_type1_stat1_value               = 500
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|stat_text                               = Generates 100% of Monster Power as Glory for this Skill on Hitting with an Attack
Requires 200 Glory to use
Banner Aura radius is 4.5 metres
Aura grants +4% to all Maximum Elemental Resistances
Aura grants 60% more Elemental Ailment Threshold
Aura grants 0.5 Flask charges per second
Banner duration is (6—9.8) seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level1_dexterity_requirement            = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 0
|level2_dexterity_requirement            = 0
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 9
|level3_dexterity_requirement            = 9
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 13
|level4_dexterity_requirement            = 13
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 17
|level5_dexterity_requirement            = 17
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 20
|level6_dexterity_requirement            = 20
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 24
|level7_dexterity_requirement            = 24
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 28
|level8_dexterity_requirement            = 28
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 32
|level9_dexterity_requirement            = 32
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 37
|level10_dexterity_requirement           = 37
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 41
|level11_dexterity_requirement           = 41
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 46
|level12_dexterity_requirement           = 46
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 51
|level13_dexterity_requirement           = 51
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 57
|level14_dexterity_requirement           = 57
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 62
|level15_dexterity_requirement           = 62
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 64
|level16_dexterity_requirement           = 64
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 70
|level17_dexterity_requirement           = 70
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 75
|level18_dexterity_requirement           = 75
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 80
|level19_dexterity_requirement           = 80
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 86
|level20_dexterity_requirement           = 86
|release_version                         = 0.1.0
}}
Dread Banner is a persistent buff skill.  After gaining Glory from hitting enemies, the skill can used to place down a Banner with an aura that grants maximum elemental resistances, elemental ailment threshold, and flask charges to allies in radius.

## Skill functions and interactions
Base Aura radius is 6 metres.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Prolonged Duration I
|t2_1 = Delayed Gratification
|t2_2 = Refraction I
|t3_1 = Prolonged Duration II
|t3_2 = Refraction II
|t4_1 = Herbalism II
|t4_2 = Precision II
|t5_1 = Refraction III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Banner Skills no longer have a shared global limit and are now limited to 1 per type of Banner. 
* They now require 100 Glory to use (previously 200), and Banners now generate half as much Glory per Hit.
* Banners Skills now have a 10 second duration at all gem levels (previously 6-9.8 seconds at levels 4-20), and the Banner Aura radius is now 4.5-6.1 metres at gem levels 4-20 (previously 6 metres at all gem levels). 
* Banner Skills now generate 50% less Glory from attacking Unique Monsters.
}}
{{Version history table row|0.5.0|
* Defiance Banner, Dread Banner, and War Banner no longer have a Movement Speed penalty during use. Now have a Banner Aura base radius of 6 metres (previously 4.5).
}}
{{Version history table row|0.3.0|
* Banners no longer gain Valour (or have any other Valour related stats), but instead generate Glory when you attack enemies. They all require 200 Glory to place. Unlike other Glory-based skills, Banners can gain Glory while the Banner is placed. All sources of Banner Valour Gained have been replaced with Banner Glory Generated.
* Banners now have a global limit of 1 allowed to be placed, but there are ways on the Passive Tree or the Tactician Ascendancy to increase this.
* Dread Banner: Aura now grants 0.5 Flask charges per second (previously 0.17), 60% more Elemental Ailment Threshold (previously 12-15%), and also now grants +4% to all Maximum Elemental Resistance. It no longer provides 12-15% more Stun Threshold. Now has a duration of 8.6-9.8 seconds at Gem levels 14-20 (previously 6.65-6.9 seconds), and Banner is no longer removed when you leave the Aura. Quality now provides 0-10% increased Reservation Efficiency (previously +0-2% more Aura Magnitudes per Valour).
}}
{{Version history table row|0.2.0c|
* Fixed a bug where Banners were not providing their benefits to players when placed.
}}
{{Version history table row|0.2.0|
* Banner Skills now have an Aura Radius of 4.5 metres (previously 4), and are now correctly considered Aura skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
