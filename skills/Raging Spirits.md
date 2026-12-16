# Raging Spirits
source: https://www.poe2wiki.net/wiki/Raging_Spirits
last_edit: 2026-12-09T13:57:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Duration skill gems, Fire skill gems, Intelligence skill gems, Item tables without results, Minion skill gems, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Raging Spirits
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemRagingSpirits
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Buff, Minion, Persistent, Fire, Duration
|gem_tier                                = 4
|skill_id                                = RagingSpiritsPlayer
|gem_description                         = While active, Fire Spells you use yourself will also summon Raging Spirits, which are short-lived flaming skulls that rush at nearby enemies and rapidly Attack them, ignoring commands. Enemies will not directly engage these Minions, and can pass through them.
|active_skill_name                       = Raging Spirits
|cast_time                               = 1.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Limit (0.1-2) Summoned Raging Spirits
|quality_type1_breakpoints               = 10.0
|quality_type1_stat1_id                  = base_number_of_raging_spirits_allowed
|quality_type1_stat1_value               = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_duration                         = 5
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = display_minion_monster_type
|static_stat2_value                      = 20
|static_stat3_id                         = minion_skill_physical_damage_%_to_convert_to_fire
|static_stat3_value                      = 70
|static_stat4_id                         = base_number_of_raging_spirits_allowed
|static_stat4_value                      = 10
|static_stat5_id                         = skill_raging_spirit_per_x_radius
|static_stat5_value                      = 15
|static_stat6_id                         = skill_raging_spirits_max_per_action
|static_stat6_value                      = 2
|static_stat7_id                         = base_skill_effect_duration
|static_stat7_value                      = 5000
|stat_text                               = Minions from this skill convert 70% of Physical Damage to Fire Damage
Limit 10 Summoned Raging Spirits
Fire Area Spells summon a Spirit per 1.5 metres of radius
Projectiles from Fire Spells summon a Spirit on hit
Maximum 2 Spirits summoned per Spell cast
Spirit duration is 5 seconds
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|inventory_icon                          = Raging Spirits
|skill_icon                              = Raging Spirits
|release_version                         = 0.1.0
}}

Raging Spirits is a persistent buff skill that causes the user to summon Fire Spirit minions on casting a fire spell.

## Skill functions and interactions
The raging spirits appear at the furthest contact the projectile makes, including with terrain. This might pair poorly with effects such as piercing because of the extra travel time before the raging spirit reaches an enemy.

## Gem level progression
{{Skill progression

}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Fire Attunement
|t1_2 = Prolonged Duration I
|t2_1 = Elemental Armament II
|t2_2 = Mysticism I
|t3_1 = Immolate
|t3_2 = Prolonged Duration II
|t4_1 = Feeding Frenzy II
|t4_2 = Mysticism II
|t5_1 = Fire Mastery
|t5_2 = Minion Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now available on the Witch page of the Spirit gemcutting menu instead of the Sorceress page.
}}
{{Version history table row|0.5.0|
* Fixed a bug where Fire Skills used by Spell Totems could generate Raging Spirits.
* Fixed a bug where Fire Skills used by Visages from Align Fate could generate Raging Spirits.
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Updated the description for Raging Spirits to clarify that the flaming skulls do not follow player commands (as they're busy raging).
}}
{{Version history table row|0.2.0c|
* Minions have approximately 15% more Life through the early Campaign, tapering down to be unchanged by Gem Level 30 (or so).
** Gem Level 10 Minions now have 41% More Damage.
** Gem Level 15 Minions now have 50% More Damage.
** Gem Level 20 Minions now have 60% More Damage.
** Gem Level 30 Minions now have 79% More Damage.
}}
{{Version history table row|0.2.0|
* Adjusted Minion Damage and Life scaling. General Damage and Life is the same early game, but lower than before at higher levels, especially past Gem level 20+.
* Fireball no longer bypasses the Raging Spirit limit. The secondary Fireball projectiles are no longer affected by additional projectiles, this was mostly to prevent performance issues when used with Wildshards Support.
* Raging Spirits now has a Spirit Duration of 5 seconds (previously 4), and a Maximum 2 Spirits summoned per Spell Cast (previously 5). The description of Raging Spirits has also been updated to make more clear that triggered spells will not summon spirits.
* Improved the performance of spawning very high amounts of Raging Spirits. If you spawn a large number of Spirits at the same time, the spawning of them is now spread out over a short duration.
}}
{{Version history table row|0.1.0d|
* (Hotfix 3) Fixed a bug where Summon Raging Spirits failed to cleanup on death when they were killed on the same frame they were created.
}}
{{Version history table row|0.1.0c|
* (Hotfix 1) Raging Spirits now only summons 5 Raging Spirits per cast at all levels. The tooltip display will be updated in a future restart patch.
* Raging Spirits can no longer be spawned from triggered Fire Skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{Sister|poewiki=Summon Raging Spirit}}
