# Herald of Blood
source: https://www.poe2wiki.net/wiki/Herald_of_Blood
last_edit: 2026-12-15T04:13:52Z
categories: AoE skill gems, Attack skill gems, Base items, Buff skill gems, Herald skill gems, Item tables without results, Pages with broken item links, Payoff skill gems, Persistent skill gems, Physical skill gems

{{Item
|rarity_id                               = normal
|name                                    = Herald of Blood
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemHeraldOfBlood
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 50
|dexterity_percent                       = 50
|gem_tags                                = Buff, Attack, Persistent, AoE, Physical, Herald, Payoff
|gem_tier                                = 4
|skill_id                                = HeraldOfBloodPlayer
|gem_description                         = While active, killing an enemy with Blood Loss will cause a bloody explosion that deals Physical Attack damage to surrounding enemies. This damage is not based on your Weapon, but is partially based on their accumulated Blood Loss. The explosion destroys their Corpse if the enemy was Normal or Magic, and has a chance to Aggravate Bleeding.
|active_skill_name                       = Herald of Blood
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Bow, Flail, Crossbow, Talisman
|equipment_requirement                   = Any Martial Weapon
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Deals +(0.2-4)% of exploded enemy's Blood Loss as unscalable Physical Attack Damage
|quality_type1_breakpoints               = 5.0
|quality_type1_stat1_id                  = skill_herald_of_blood_bleeding_enemies_explode_for_%_blood_loss_as_unscalable_physical_damage
|quality_type1_stat1_value               = 200
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = display_herald_of_blood_behaviour
|static_stat2_value                      = 1
|static_stat3_id                         = quality_display_herald_of_blood_is_gem
|static_stat3_value                      = 1
|stat_text                               = {{c|gem|Explosion}}
(4-104) to (6-160) base Physical Damage
Can't be Evaded
Explosion radius is 1.5 metres
Deals 15% of exploded enemy's Blood Loss as unscalable Physical Attack Damage
(40-59)% chance to Aggravate Bleeding on Hit

{{c|gem|Buff}}
Enemies with Blood Loss you kill explode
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
|release_version                         = 0.2.0
}}

Herald of Blood is a persistent herald buff skill that requires a martial weapon. Whenever you kill an enemy with any amount of Blood Loss, its explodes and deals physical damage based on the Blood Loss amount. It also passively grants the user increased bleeding magnitude.

__TOC__

## Skill functions and interactions
Blood Loss and therefore Herald of Blood's explosion will not occur if an enemy is one-shot by a hit from full life, as no damage over time is taken even if a debuff causing it is inflicted, unless you have an effect that allows hit damage to accumulate Blood Loss.

Herald of Blood is one of the rare on-kill explosion effects that doesn't destroy the corpse.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Pin I
|t1_2 = Vitality I
|t2_1 = Herbalism I
|t2_2 = Overreach
|t3_1 = Strong Hearted
|t4_1 = Herbalism II
|t4_2 = Vitality II
|t5_1 = Blind II
|t5_2 = Physical Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer destroys the corpses of enemies it causes to explode.
* Now grants 10-29% increased Magnitude of Bleeding you Inflict at gem levels 4-20, and no longer grants 43-59% Chance to Aggravate Bleeding.
}}
{{Version history table row|0.5.0|
* Fixed an issue where Herald of Blood incorrectly state that its damage was based on maximum Life, it now correctly states that its damage is based on Blood Loss.
}}
{{Version history table row|0.2.0e|
* Herald of Blood no longer destroys the corpses of Rare and Unique monsters when they explode, allowing you to use Ritual Sacrifice on the Rare monsters.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
* The on-kill effects of Herald skills can no longer trigger from kills caused by Herald skills.
}}
{{Version history table end}}

{{Navbox Skills}}
