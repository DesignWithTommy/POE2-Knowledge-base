# Manifest Weapon
source: https://www.poe2wiki.net/wiki/Manifest_Weapon
last_edit: 2026-12-09T17:42:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy active skills, Base items, Companion skill gems, Minion skill gems, Pages with broken item links, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Manifest Weapon
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyManifestWeapon
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Minion, Companion, Persistent
|gem_tier                                = 0
|skill_id                                = ManifestWeaponPlayer
|gem_description                         = Manifest a copy of your main hand Melee Martial Weapon as an immortal Companion to fight by your side. In addition to its standard Strikes, the Manifested Weapon gains an additional Attack depending on its weapon type.
|active_skill_name                       = Manifest Weapon
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Flail, Talisman
|equipment_requirement                   = Any Melee Martial Weapon
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (1-20)% increased Minion Attack Speed
|quality_type1_stat1_id                  = minion_attack_speed_+%
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = is_resummoning_minion
|static_stat1_value                      = 1
|static_stat2_id                         = skill_desired_amount_override
|static_stat2_value                      = 1
|static_stat3_id                         = active_skill_minion_1%_attack_speed_+%_per_X_player_dexterity
|static_stat3_value                      = 3
|static_stat4_id                         = minion_1%_damage_+%_per_X_player_strength
|static_stat4_value                      = 1
|stat_text                               = Minions from this skill have 1% increased Attack Speed
per 3 of your Dexterity
Minions from this skill have 1% increased Damage
per 1 of your Strength
|level1                                  = 1
|level1_level_requirement                = 0
|level2                                  = 2
|level2_level_requirement                = 3
|level3                                  = 3
|level3_level_requirement                = 6
|level4                                  = 4
|level4_level_requirement                = 10
|level5                                  = 5
|level5_level_requirement                = 14
|level6                                  = 6
|level6_level_requirement                = 18
|level7                                  = 7
|level7_level_requirement                = 22
|level8                                  = 8
|level8_level_requirement                = 26
|level9                                  = 9
|level9_level_requirement                = 31
|level10                                 = 10
|level10_level_requirement               = 36
|level11                                 = 11
|level11_level_requirement               = 41
|level12                                 = 12
|level12_level_requirement               = 46
|level13                                 = 13
|level13_level_requirement               = 52
|level14                                 = 14
|level14_level_requirement               = 58
|level15                                 = 15
|level15_level_requirement               = 64
|level16                                 = 16
|level16_level_requirement               = 66
|level17                                 = 17
|level17_level_requirement               = 72
|level18                                 = 18
|level18_level_requirement               = 78
|level19                                 = 19
|level19_level_requirement               = 84
|level20                                 = 20
|level20_level_requirement               = 90
|inventory_icon                          = Ascendancy
|drop_enabled                            = false
|drop_text                               = Granted by the Smith of Kitava ascendancy notable Living Weapon.
|release_version                         = 0.2.0
}}

Manifest Weapon is a skill granted by the Smith of Kitava ascendancy notable Living Weapon. It summons an invincible copy of your equipped melee martial weapon as a Companion minion. The weapon attacks using strikes and gains an additional attack based on its weapon type.

## Skill functions and interactions
The manifested weapon is an exact copy of your main hand weapon. Leeching effects on the weapon do not transfer to you when the companion attacks.

{| class="wikitable"
|+ Manifested weapons
|-
! Melee weapon !! Additional attack !! Additional attack effects
|-
| Dagger ||  ||
|-
| Mace || Slam || Slam has a cooldown of 6 seconds
|-
| Quarterstaff || Sweep || Sweep has a cooldown of 6 seconds
|-
| Spear || Dash || Dash has a cooldown of 3 seconds
|-
| Sword ||  ||
|-
| Talisman || Rake || Rake has a cooldown of 6 seconds
|}

Increases to Attack Speed (such as Rapid Attacks I) decrease the attack time before the additional attack is performed.

You must have a martial weapon equipped in order for Manifest Weapon to work. Facebreaker or {{psl|Hollow Palm Technique}} will not allow you to have an animated weapon companion while unarmed.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Bleed I
|t1_2 = Brutality I
|t1_3 = Rapid Attacks I
|t2_1 = Armour Break I
|t2_2 = Brutality II
|t2_3 = Maim
|t3_1 = Armour Break II
|t3_2 = Bleed II
|t4_1 = Culling Strike I
|t4_2 = Heavy Swing
|t4_3 = Impale
|t5_1 = Bleed III
|t5_2 = Brutality III
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Weapons manifested by Manifest Weapon from the Living Weapon Ascendancy Passive Skill have been forged anew, and now deal 50% more damage.
}}
{{Version history table row|0.5.0|
* Fixed a bug where some types of reviving minion that are intended to inherit player movement speed modifiers were not doing so. Specifically: Smith of Kitava's Manifest Weapon, Rhoa Mount (while the player is dismounted), and Hyenas summoned by the Hysseg's Claw Unique Talisman. 
}}
{{Version history table row|0.4.0|
* The Manifest Weapon Skill granted by Living Weapon on Smith of Kitava now changes target less frequently, and thus spends more time actively attacking. Additionally:
** As a Mace, now has a cooldown of 6 seconds (from 10 seconds) for its Slam Skill.
** As a Quarterstaff, now has a cooldown of 6 seconds (from 10 seconds) on its Sweep Skill.
** As a Spear, fixed a bug where the damage dealt while it was Dashing towards enemies didn't cover the full distance of the Dash.
}}
{{Version history table row|0.3.0|
* The Manifest Weapon Skill granted by the Living Weapon Notable Passive Skill no longer grants Minions from this Skill have 1% increased Accuracy Rating per 3 of your Dexterity. Instead, Minions from this Skill now have 1% increased Attack Speed per 3 of your Dexterity.
}}
{{Version history table row|0.2.0g|
* Fixed a bug where Manifested Weapons died when taking damage for you.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
