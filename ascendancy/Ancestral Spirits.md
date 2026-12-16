# Ancestral Spirits
source: https://www.poe2wiki.net/wiki/Ancestral_Spirits
last_edit: 2026-12-08T17:53:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy active skills, Base items, Duration skill gems, Minion skill gems, Stubs, Trigger skill gems

{{stub}}
{{Item
|rarity_id                               = normal
|name                                    = Ancestral Spirits
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemAscendancyAncestralSpirits
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Minion, Trigger, Duration
|gem_tier                                = 0
|skill_id                                = AncestralSpiritsPlayer
|gem_description                         = This skill is Triggered each time you summon a Totem, summoning an Ancestral Spirit Minion to fight for you. If the Totem dies then the Ancestral Spirit triggered by it's summoning will die too.
|active_skill_name                       = Ancestral Spirits
|cast_time                               = 0.0
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions have (1-20)% more Maximum Life
|quality_type1_stat1_id                  = active_skill_minion_life_+%_final
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = skill_triggered_when_summoning_totem
|static_stat2_value                      = 1
|static_stat3_id                         = triggerable_in_any_set
|static_stat3_value                      = 1
|static_stat4_id                         = active_skill_minion_1%_attack_speed_+%_per_X_player_dexterity
|static_stat4_value                      = 3
|static_stat5_id                         = display_modifiers_to_totem_life_effect_these_minions
|static_stat5_value                      = 1
|static_stat6_id                         = minion_1%_damage_+%_per_X_player_strength
|static_stat6_value                      = 1
|stat_text                               = Minions from this skill have 1% increased Attack Speed
per 3 of your Dexterity
Modifiers to Totem Life also affects Minions from this Skill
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
|drop_text                               = Granted by the Warbringer ascendancy notable Answered Call.
|release_version                         = 0.1.0
}}

Ancestral Spirits is a minion skill granted by the Warbringer ascendancy notable Answered Call. This skill triggers whenever the player summons a totem. It causes the player's totems to summon an Ancestral Spirit minion to fight along side them.

## Skill functions and interactions
Each of your Totems will summon a random Ancestral Spirit Minion to fight for you. If the Totem that summoned the Minion dies, the corresponding Ancestral Spirit will also die.

### Ancestral Spirits
* Ancestral Jadecaster: Attacks with ranged projectiles that deal cold damage; can encase enemies in jade to Pin them (10 second cooldown); pinned enemies take 20% increased damage
* Ancestral Jade Hulk: Attacks with a Leap Slam and unleashes a warcry that buffs allies with 50% increased Damage and 25% surpassing chance to create aftershocks with slams (30 second cooldown)
* Ancestral Warhorn: Attacks with a slam and can blows on its horn to provide a buff that grants 10 Rage on Hit, 20% increased Skill Speed, and splash damage to strikes (12 second cooldown)
* Ancestral Spirit Turtle: Has the Paua Shell Aura, which grants 80% increased Defences, 40% increased Block Chance, and grants an endurance charge every 6 seconds

## Gem level progression
{{Skill progression}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Magnified Area I
|t1_2 = Meat Shield I
|t1_3 = Prolonged Duration I
|t2_1 = Infernal Legion I
|t2_2 = Maim
|t2_3 = Pin II
|t3_1 = Magnified Area II
|t3_2 = Meat Shield II
|t3_3 = Prolonged Duration II
|t4_1 = Culling Strike I
|t4_2 = Impale
|t5_1 = Infernal Legion III
|t5_2 = Minion Mastery
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Ancestral Spirits Skill granted by the Answered Call Ascendancy Passive Skill now have additional effects.
** The Ancestral Jadecaster now causes enemies it pins to take 20% increased Physical damage.
** The Ancestral Jade Hulk now also grants 25% surpassing chance for slams to cause Aftershocks to allies buffed by its warcry.
** The Ancestral Warhorn now causes allies it buffs to deal splash damage with Strikes.
** The Ancestral Spirit Turtle now causes you to gain an Endurance Charge every 6 seconds while inside its aura.
}}
{{Version history table row|0.4.0|
* The Ancestral Warhorn minion summoned by Warbringer's Answered Call notable now more consistently hits close-up enemies with the second part of its slam attack.
}}
{{Version history table row|0.3.0|
* The Ancestral Spirits Skill granted by the Answered Call Notable Passive Skill no longer grants Minions from this Skill have 1% increased Accuracy Rating per 3 of your Dexterity. Instead, Minions from this Skill now have 1% increased Attack Speed per 3 of your Dexterity.
* Ancestral Spirits from the Answered Call Notable Passive Skill have also been improved. They now appear faster and start using skills sooner.
* Ancestral Jade Hulk no longer Charges, it instead uses a Warcry to buff nearby Allies to have 50% increased Damage. Their Leap Slam has also been improved.
* Ancestral Jadecaster has had its Spell Casting range increased. The Pinning Jade Storm has had its Area of Effect increased and the delay between it forming and exploding has been reduced.
* Ancestral Warhorn's horn buff and horn slam have had their Area of Effect and Duration increased.
* Ancestral Spirit Turtle's Aura has had its Area of Effect increased.
}}
{{Version history table row|0.2.0d|
* Fixed a bug where the Ancestral Spirits skill, granted by the Answered Call Warbringer Ascendancy Passive Skill, wasn't triggering when Summoning a Totem.
}}
{{Version history table row|0.2.0|
* The Ancestral Spirits Skill granted by the Answered Call Ascendancy Passive Skill now has "Minions from this Skill have 1% increased Accuracy Rating per 3 of your Dexterity", and "Minion from this Skill have 1% increased Damage per 3 of your Strength". The Minions granted by this Skill have had the following changes:
* Ancestral Jadecaster's Pinning Skill has had its cooldown lowered to 10 seconds (previously 15).
* Ancestral Jade Hulk damage now has 300% more Stun Buildup (previously 200%).
* The Warcaller's Bellow buff from the Ancestral Warhorn now grants 10 Rage on Hit (previously 5), and 20% increased Skill Speed (previously 10%).
* The Paua Shell Aura from the Ancestral Spirit Turtle now grants nearby Allies 80% increased Defences (previously 50%), and 40% increased Block Chance (previously 25%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
