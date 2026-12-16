# Hollow Form
source: https://www.poe2wiki.net/wiki/Hollow_Form
last_edit: 2026-12-09T18:20:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy active skills, Attack skill gems, Base items, Channelling skill gems, Melee skill gems, Pages with broken item links, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Hollow Form
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyHollowForm
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, Melee, Sustained, Channelling, Meta
|gem_tier                                = 0
|skill_id                                = HollowFormPlayer
|gem_description                         = Channel to create fleeting images of your astral self near the target location. The images perform a Socketed Melee Attack once then vanish, targeting the closest enemy if possible. The images cannot perform Channelled Skills or Conditional Skills. Consuming a Power Charge creates additional images.
|active_skill_name                       = Hollow Form
|item_class_id_restriction               = One Hand Sword, Two Hand Sword, One Hand Axe, Two Hand Axe, One Hand Mace, Two Hand Mace, Warstaff, Claw, Dagger, Spear, Flail, Talisman
|equipment_requirement                   = Any Melee Martial Weapon
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = (0.5-10)% chance to not remove a Power Charge but still count as consuming it
|quality_type1_stat1_id                  = 
|quality_type1_stat1_value               = 
|static_attack_speed_multiplier          = 70
|stat_text                               = Images can be created within 6 metre radius of you
Creating an Image spends 80% of Socketed Skill's Cost
Consumes a Power Charge to create 2 additional Images
Socketed Skills cannot consume Charges
Socketed Skills have 30% less Attack speed
Socketed Skills deal 15% less damage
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
|drop_text                               = Granted by the Martial Artist ascendancy notable Hollow Form Technique.
|release_version                         = 0.5.0
}}

Hollow Form is a channelling melee attack meta skill granted by the Martial Artist ascendancy notable Hollow Form Technique that creates image proxies that use a socketed attack skill once before vanishing. Consuming a power charge creates additional images.

## Skill functions and interactions
The Images cannot use channelling or conditional skills.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Rapid Attacks I
|t1_2 = Perpetual Charge
|t1_3 = Steadfast I
|t2_1 = Cadence
|t2_2 = Heightened Charges
|t3_1 = Steadfast II
|t3_2 = 
|t4_1 = Rapid Attacks II
|t4_2 = 
|t5_1 = Rapid Attacks III
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Hollow Form Skill granted by the Hollow Form Technique Ascendancy Skill now has You cannot gain Power Charges while using this Skill.
* Support gems no longer assume that attacks hit enemies, meaning that attacks that do not hit (currently Hollow Form and throwing a Trap) will no longer be supported by many support gems. These gems will still support skills socketed into Hollow Form or the Trap's triggered skill if possible. The main effect of this change is to prevent misleading socketing of support gems that cannot support the damaging skill, which could previously be socketed into Hollow Form despite having no useful effect. Many support gems that support attacks have had their descriptions adjusted to reflect this change.
}}
{{Version history table row|0.5.1|
* (Hotfix 5) Fixed a bug where players could not assign a weapon set to Hollow Form when playing with a controller.
* (Hotfix 7) Fixed an issue that could lead to a disconnection for "Performing too many actions" while using Hollow Form.
* (Hotfix 8) Reverted changes to Hollow Form from Hotfix 7 since they introduced unintended behaviour when using move-only on a mouse click.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
