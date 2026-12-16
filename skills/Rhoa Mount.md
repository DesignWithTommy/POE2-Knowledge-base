# Rhoa Mount
source: https://www.poe2wiki.net/wiki/Rhoa_Mount
last_edit: 2026-12-11T18:03:01Z
categories: Base items, Buff skill gems, Companion skill gems, Dexterity skill gems, Item tables without results, Minion skill gems, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Rhoa Mount
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemRhoaMount
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 100
|gem_tags                                = Minion, Buff, Companion, Persistent
|gem_tier                                = 14
|skill_id                                = RhoaMountPlayer
|gem_description                         = Harnesses a Companion Rhoa you can mount while you're wielding a Bow or Spear. While mounted you can use Bow, thrown Spear, and Mark Skills, and are much less slowed while using Skills, but being Hit will cause Heavy Stun buildup. While you aren't mounted, the Rhoa will attack your enemies alongside you with its beak, but can be damaged.
|active_skill_name                       = Rhoa Mount
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions have (1-20)% more Maximum Life
|quality_type1_stat1_id                  = active_skill_minion_life_+%_final
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 100
|static_stat1_id                         = display_statset_no_hit_damage
|static_stat1_value                      = 1
|static_stat2_id                         = is_resummoning_minion
|static_stat2_value                      = 1
|static_stat3_id                         = minion_accuracy_rating_+%
|static_stat3_value                      = 100
|static_stat4_id                         = minion_base_resummon_time_ms
|static_stat4_value                      = 12000
|static_stat5_id                         = rhoa_movement_speed_penalty_+%_final_while_performing_action
|static_stat5_value                      = -100
|stat_text                               = 100% reduced Movement Speed Penalty from
using Skills while mounted
|level1                                  = 1
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level2                                  = 2
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level3                                  = 3
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level4                                  = 4
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level5                                  = 5
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level6                                  = 6
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level7                                  = 7
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level8                                  = 8
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level9                                  = 9
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level10                                 = 10
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level11                                 = 11
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level12                                 = 12
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level13                                 = 13
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level14                                 = 14
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level15                                 = 15
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level16                                 = 16
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level17                                 = 17
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level18                                 = 18
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level19                                 = 19
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level20                                 = 20
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|release_version                         = 0.2.0
}}

Rhoa Mount is a minion skill. It summons a Rhoa Companion that can be mounted. While mounted, you can use bow, ranged spear, and mark skills without dismounting. You gain greatly reduced movement speed penalty while mounted, but any hits you take while riding the mount will accumulate Player Heavy Stun which will start decaying after 2 seconds.

## Skill functions and interactions
Taking hits while on the Rhoa Mount will accumulate heavy stun; when it reaches full, the player will be forcibly dismounted and knocked down for a duration which cannot be mitigated through regular stun mitigation. The heavy stun accumulation is independent of damage taken.

While mounted, the Rhoa Mount becomes undamagable and all damage will be directed at the player; any defensive modifiers on the mount will not be applied to the player. Damage redirection effects such as Loyalty will not take effect while mounted.

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Elemental Army
|t1_2 = Last Gasp
|t1_3 = Meat Shield I
|t2_1 = Blind I
|t2_2 = Loyalty
|t2_3 = Maim
|t3_1 = Meat Shield II
|t3_2 = Warm Blooded
|t4_1 = Culling Strike I
|t4_2 = Hulking Minions
|t4_3 = Incision
|t5_1 = Minion Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Fixed a bug where some types of reviving minion that are intended to inherit player movement speed modifiers were not doing so. Specifically: Smith of Kitava's Manifest Weapon, Rhoa Mount (while the player is dismounted), and Hyenas summoned by the Hysseg's Claw Unique Talisman. 
}}
{{Version history table row|0.4.0|
* Rhoa Mount: No longer increases your Movement Speed. Now has 100% reduced Movement Speed penalty from using Skills while mounted (previously 80%). Now reserves 100 spirit (previously 60).
* Fixed a bug where you couldn't pick up items or interact with objects while mounted on a Rhoa Mount.
* Fixed an instance in which you would gain the benefits of Rhoa Mount while you are dismounted.
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Rhoa Mount: Now grants 15% increased movement speed while mounted. However, it now grants 80% less movement speed penalty while using skills (previously 100%), approximately cancelling out the bonus while using a skill. Heavy Stun buildup on you now starts decaying if you avoid getting hit for 2 seconds while riding the Rhoa.
}}
{{Version history table row|0.2.0c|
* Minions have approximately 15% more Life through the early Campaign, tapering down to be unchanged by Gem Level 30 (or so).
** Gem Level 10 Minions now have 41% More Damage.
** Gem Level 15 Minions now have 50% More Damage.
** Gem Level 20 Minions now have 60% More Damage.
** Gem Level 30 Minions now have 79% More Damage.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
