# Magma Barrier
source: https://www.poe2wiki.net/wiki/Magma_Barrier
last_edit: 2026-12-09T13:56:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Articles describing bugs, Articles with unconfirmed statements, Attack skill gems, Base items, Buff skill gems, Fire skill gems, Item tables without results, Melee skill gems, Persistent skill gems, Spirit gems, Strength skill gems, Trigger skill gems

{{Item
|rarity_id                               = normal
|name                                    = Magma Barrier
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemMagmaBarrier
|help_text                               = Skills can be managed in the Skills Panel.
|strength_percent                        = 100
|gem_tags                                = Buff, Attack, Persistent, AoE, Melee, Trigger, Fire
|gem_tier                                = 4
|skill_id                                = MagmaBarrierPlayer
|additional_skill_ids                    = MagmaSprayPlayer
|gem_description                         = While active, increases your Block Chance passively and imbues your Shield with lava over time. When fully imbued, your next Block with your Shield raised will expend the lava to create an explosion, granting you an Endurance Charge.
|active_skill_name                       = Magma Barrier
|item_class_id_restriction               = Shield, Buckler
|equipment_requirement                   = Shield, Buckler
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = +(0.25-5)% increased Block chance
|quality_type1_breakpoints               = 4.0
|quality_type1_stat1_id                  = skill_igneous_shield_grants_block_chance_+%
|quality_type1_stat1_value               = 250
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = igneous_shield_gain_endurance_charge_on_block
|static_stat2_value                      = 1
|static_stat3_id                         = igneous_shield_charge_up_time_ms
|static_stat3_value                      = 8000
|static_stat4_id                         = skill_igneous_shield_grants_block_chance_+%
|static_stat4_value                      = 25
|stat_text                               = {{c|gem|Buff}}
Fully imbues Shield in 8 seconds
% reduced Imbuement time
Grants 25% increased Block chance
{{c|gem|Magma Spray}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|5.00%}}
{{c|gemproperty|Attack Damage:}} {{c|value|(170-694)% of base}}
5 to 7 Added Fire damage per 15 Armour on Shield
5 to 7 Added Fire damage per 15 Evasion on Shield
(4-103) to (6-155) Base Off Hand Fire Damage
Magma Spray radius is 2.8 metres
|level1                                  = True
|level1_level_requirement                = 0
|level1_strength_requirement             = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_strength_requirement             = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_strength_requirement             = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_strength_requirement             = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_strength_requirement             = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_strength_requirement             = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_strength_requirement             = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_strength_requirement             = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_strength_requirement             = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_strength_requirement            = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_strength_requirement            = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_strength_requirement            = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_strength_requirement            = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_strength_requirement            = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_strength_requirement            = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_strength_requirement            = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_strength_requirement            = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_strength_requirement            = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_strength_requirement            = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_strength_requirement            = 157
|skill_icon                              = Magma Barrier
|release_version                         = 0.1.0
}}

Magma Barrier is an persistent buff skill. When you active block an attack with {{sl|Raise Shield}} or {{sl|Parry}}, it triggers a magma spray attack that deals fire damage based on your shield's armour and evasion rating to enemies in front of you and grants an endurance charge. The effect must then recharge before it can be used again. It also passively grants increased block chance.

## Skill functions and interactions
Base damage from this skill scales off of the equipped shield's Armour and Evasion Rating. Conditional modifiers that increase the Armour and/or Evasion provided by the shield do not contribute towards the skill's damage. Passive skills with the mod X% increased Defences from Equipped Shield does not affect the skill's damage.

Your weapon's local modifiers will not scale the damage of this skill. Damage is classified as off-hand damage regardless of the type of weapon you have equipped in your main hand or if you're unarmed.

Blocking with Magma Barrier during the first 0.5 seconds of its activation will not place Magma Barrier on its internal cooldown, allowing it to be used in quick succession with each successful block that is within the allotted window.{{Bug}}{{confirm}}

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Charge Profusion I
|t1_2 = Fire Attunement
|t1_3 = Rage I
|t2_1 = Direstrike I
|t2_2 = Elemental Armament II
|t2_3 = Thornskin I
|t3_1 = Close Combat I
|t3_2 = Cool Headed
|t3_3 = Immolate
|t4_1 = Culling Strike I
|t4_2 = Direstrike II
|t4_3 = Thornskin II
|t5_1 = Charge Profusion II
|t5_2 = Culling Strike II
|t5_3 = Fire Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now states that Modifiers to Cooldown Recovery Rate also apply to Imbuement Time, this is a descriptional change only.
* The charge time is now a cooldown modifiable repeat interval.
* Now becomes fully Imbued after 4 seconds (previously 8).
}}
{{Version history table row|0.5.0|
* Now deals 5 to 7 Added Fire Damage per 15 Armour and Evasion on Shield (previously 6 to 8).
}}
{{Version history table row|0.3.0|
* Magma Barrier: Now passively increases your chance to Block while active. Over time, it charges up with lava. While fully charged, your next Block with your Shield raised will spray lava in front of you and grant you an Endurance Charge. Now grants 25% increased Block Chance. Magma Spray now has 6 to 8 Added Fire Damage per 15 Evasion on Shield, and has a radius of 2.8 metres. Magma Spray deals 12-103 to 20-155 Base Off Hand Fire Damage at Gem levels 3-20 (previously 23-177 to 34-265), and 227%-684% Attack Damage (previously 172-471%). Quality now provides +0-5% increased Block Chance (previously Raising your shield infuses it with magma for 0-0.2 seconds).
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* Magma Spray (from the Magma Barrier skill) now deals 6-10 to 151-226 base Fire damage at gem levels 1-20 (previously 4-7 to 234-351). It now has 6 to 8 Added Fire Damage per 15 Armour on Shield at all levels (previously 2-4 at gem level 1 and 3-6 at gem level 20). It now has a damage effectiveness of 130-405% (previously 120-490%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
