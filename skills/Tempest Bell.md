# Tempest Bell
source: https://www.poe2wiki.net/wiki/Tempest_Bell
last_edit: 2026-12-07T01:21:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE skill gems, Attack skill gems, Base items, Conditional skill gems, Duration skill gems, Item tables without results, Melee skill gems, Sustained skill gems

{{Item
|rarity_id                               = normal
|name                                    = Tempest Bell
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemTempestBell
|help_text                               = Skills can be managed in the Skills Panel.
|dexterity_percent                       = 50
|intelligence_percent                    = 50
|gem_tags                                = Attack, AoE, Melee, Sustained, Duration, Conditional
|gem_tier                                = 3
|skill_id                                = TempestBellPlayer
|gem_description                         = Build Combo by successfully Striking Enemies with other skills. After reaching maximum Combo, use this skill to cause the Bell on your staff to grow to massive size as you drop it on the ground. The Bell damages enemies on impact and can be Hit by your skills, creating a damaging shockwave. Elemental Ailments applied to the Bell cause its shockwaves to deal extra damage of the corresponding type, and Hits which would have caused Knockback increase the area of effect of the shockwaves.
|active_skill_name                       = Tempest Bell
|item_class_id_restriction               = Warstaff
|equipment_requirement                   = Quarterstaff
|cast_time                               = 1.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Shockwave deals (0.15-3)% more Damage per Hit taken by Bell
|quality_type1_breakpoints               = 6.666666666666667
|quality_type1_stat1_id                  = tempest_bell_damage_+%_final_per_time_hit
|quality_type1_stat1_value               = 150
|static_stored_uses                      = 1
|static_cooldown                         = 0.5
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 120
|static_duration                         = 6
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat2_value                      = 1
|static_stat3_id                         = cannot_damage_bell
|static_stat3_value                      = 1
|static_stat4_id                         = combo_only_stacks_from_hits_with_weapon_restriction
|static_stat4_value                      = 1
|static_stat5_id                         = dps_display_statset_index
|static_stat5_value                      = 2
|static_stat6_id                         = is_area_damage
|static_stat6_value                      = 1
|static_stat7_id                         = melee_conditional_step_distance
|static_stat7_value                      = 21
|static_stat8_id                         = skill_cannot_be_stunned
|static_stat8_value                      = 1
|static_stat9_id                         = skill_show_tempest_bell_on_staff
|static_stat9_value                      = 1
|static_stat10_id                        = active_skill_required_number_of_combo_stacks
|static_stat10_value                     = 4
|static_stat11_id                        = base_combo_stacks_decay_delay_ms
|static_stat11_value                     = 8000
|static_stat12_id                        = base_number_of_tempest_bells_allowed
|static_stat12_value                     = 1
|static_stat13_id                        = base_skill_effect_duration
|static_stat13_value                     = 6000
|static_stat14_id                        = bell_hit_limit
|static_stat14_value                     = 10
|static_stat15_id                        = quality_display_tempest_bell_is_gem
|static_stat15_value                     = 1
|stat_text                               = {{c|gem|Tempest Bell}}
Requires 4 Combo to use
This Skill Loses Combo if it generates no Combo for 8 seconds
Limit (1-3) Bells
Bell duration is 6 seconds
Bell is destroyed after 10 Hits
Can be Ancestrally Boosted as though a STrike
{{c|gem|Impact}}
{{c|gemproperty|Attack Damage:}} {{c|value|(100–408)% of base}}
Impact radius is 2.1 metres

{{c|gem|Shockwave}}
{{c|gemproperty|Attack Damage:}} {{c|value|(45–119)% of base}}
30% more Area of Effect per 0.1 metres of
Knockback the triggering Hit would have caused
Gains 30% of Physical Damage as Extra Damage of each Type matching an Elemental Ailment on the Bell
Shockwave radius is 2.6 metres
Shockwave can be triggered once every 0.3 seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 14
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 0
|level2_intelligence_requirement         = 0
|level2_cost_amounts                     = 16
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 9
|level3_intelligence_requirement         = 9
|level3_cost_amounts                     = 19
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 13
|level4_intelligence_requirement         = 13
|level4_cost_amounts                     = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 17
|level5_intelligence_requirement         = 17
|level5_cost_amounts                     = 24
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 20
|level6_intelligence_requirement         = 20
|level6_cost_amounts                     = 27
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 24
|level7_intelligence_requirement         = 24
|level7_cost_amounts                     = 31
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 28
|level8_intelligence_requirement         = 28
|level8_cost_amounts                     = 34
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 32
|level9_intelligence_requirement         = 32
|level9_cost_amounts                     = 38
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 37
|level10_intelligence_requirement        = 37
|level10_cost_amounts                    = 42
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 41
|level11_intelligence_requirement        = 41
|level11_cost_amounts                    = 46
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 46
|level12_intelligence_requirement        = 46
|level12_cost_amounts                    = 50
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 51
|level13_intelligence_requirement        = 51
|level13_cost_amounts                    = 55
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 57
|level14_intelligence_requirement        = 57
|level14_cost_amounts                    = 60
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 62
|level15_intelligence_requirement        = 62
|level15_cost_amounts                    = 66
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 64
|level16_intelligence_requirement        = 64
|level16_cost_amounts                    = 71
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 70
|level17_intelligence_requirement        = 70
|level17_cost_amounts                    = 77
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 75
|level18_intelligence_requirement        = 75
|level18_cost_amounts                    = 84
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 80
|level19_intelligence_requirement        = 80
|level19_cost_amounts                    = 91
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 86
|level20_intelligence_requirement        = 86
|level20_cost_amounts                    = 98
|release_version                         = 0.1.0
}}
Tempest Bell is a quarterstaff skill. This skill requires building up enough Combo with melee strikes before it can be used. The skill places down a bell and deals damage in an area. Hitting the bell will cause it to ring, releasing a shockwave that deals damage to all enemies around it. Applying elemental ailments like freeze or shock to the bell will add elemental damage to the strikes, and applying knockback to the bell will increase the shockwave's AoE instead.

## Skill functions and interactions
* Shockwaves can only be released once every 0.25 seconds (250 milliseconds). This cooldown period cannot be modified.

This skill interacts with {{sl|Gathering Storm}}, which causes perfectly timed dashes to destroy Tempest Bells to create a more powerful shockwave that creates shocked ground and destroys the bell.

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Overabundance I
|t1_3 = Rage I
|t2_1 = Delayed Gratification
|t2_2 = Durability
|t2_3 = Embitter
|t3_1 = Ambrosia II
|t3_2 = Close Combat I
|t3_3 = Magnified Area II
|t4_1 = Heavy Swing
|t4_2 = Overabundance II
|t4_3 = Rage II
|t5_1 = Close Combat II
|t5_2 = Heft
|t5_3 = Rage III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Tempest Bell: Can now be Ancestrally Boosted as though it were a Strike skill, and its maximum number of active Bells has been increased to 3 (previously 1), greatly improving its combo potential. Its Shockwave now deals 45-119% of Attack Damage at Gem levels 3-20 (previously 60-132%), and can trigger once every 0.3 seconds instead of 0.25 seconds.
}}
{{Version history table row|0.4.0|
* Tempest Bell: Impact radius is now 2.1 metres (previously 1.8). Bell shockwave radius is now 2.6 metres (previously 2.4). Tempest Bell's Hitbox has been increased.
}}
{{Version history table row|0.3.0|
* Tempest Bell: Quality now provides 0-3% more Damage per Hit the Active Bell has taken, instead of Bell is destroyed after +0-2 Hits.
}}
{{Version history table row|0.2.0b|
* Tempest Bell's Combo required to use has been reduced from 10 to 4.
}}
{{Version history table row|0.2.0|
* Many Skills have had their base damage and/or damage growth per level rebalanced. Most of these changes are not specifically mentioned below as the changes are too widespread.
* The mana cost for all Attacks, Marks and Warcries has been reduced, most notably at higher Gem levels.
* Tempest Bell's impact now deals 146-490% of Attack Damage at Gem levels 3-20 (previously 145-316%). Now requires 10 Combo to use (previously 4), and the Bell is destroyed after 10 Hits at all Gem levels (previously 10-19 at Gem levels 3-20). Quality now causes the Bell to be destroyed after +0-2 Hits (previously +0-6).
* Tempest Bell's shockwave no longer has "Deals 30% more Damage per Elemental Ailment afflicting the Bell" or "60% of Physical Damage converted to the corresponding damage type of each Elemental Ailment afflicting the Bell". Instead, it now has "Gains 30% of Physical Damage as extra Damage of each Type matching an Elemental Ailment on the Bell". It also now deals 60-132% of Attack Damage at Gem levels 3-20 (previously 96-211%)
* Tempest Bell can now only trigger a shockwave every 250 milliseconds. This value is a strict limit, not a Cooldown - as such it cannot be modified by Cooldown Recovery modifiers.
* Tempest Bell's limit on number of bells placed is now shared between different copies of the skill.
}}
{{Version history table row|0.1.1c|
* Hitting inanimate objects, such as Ice Crystals, Tempest Bell or Vine Arrow plants, can no longer cause your trigger skills to generate energy.
* Made further changes to reduce the aggressive targeting of Tempest Bell when using a controller.
}}
{{Version history table row|0.1.1|
* Auto-targeting no longer aggressively prioritises larger enemies and objects (such as Tempest Bell).
}}
{{Version history table row|0.1.0d|
* Fixed a bug where Tempest Bell could become invisible.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
