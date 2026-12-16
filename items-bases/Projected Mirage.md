# Projected Mirage
source: https://www.poe2wiki.net/wiki/Projected_Mirage
last_edit: 2026-12-08T19:38:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff meta gems, Dexterity meta gems, Duration meta gems, Item tables without results, Persistent meta gems, Trigger meta gems

{{Item
|rarity_id                               = normal
|name                                    = Projected Mirage
|class_id                                = Meta Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemMirageArcher
|help_text                               = Place one or more Skill Gems into this Meta Gem's sockets in the Skills Panel. The socketed Skills will be incorporated into the Meta Gem's effect.
|dexterity_percent                       = 100
|gem_tags                                = Buff, Persistent, Trigger, Duration, Meta
|gem_tier                                = 8
|skill_id                                = MetaMirageArcherPlayer
|additional_skill_ids                    = SupportMirageArcherPlayer, MirageArcherSpawnPlayer
|gem_description                         = While active, dodge rolling will create a Mirage that uses socketed ranged Attacks for a short duration, then vanish.
|active_skill_name                       = Projected Mirage
|item_class_id_restriction               = Spear, Bow, Crossbow
|equipment_requirement                   = Spear, Bow, Crossbow
|cast_time                               = 0.0
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 60
|stat_text                               = Socketed Skills cannot consume Charges
Mirages deal 30% less Damage
{{c|gem|Mirage}}
{{c|gemproperty|Cooldown Time:}} {{c|value|10.00s}}
Mirage Duration is (5.05-6.00) seconds
|level1                                  = True
|level1_level_requirement                = 0
|level1_dexterity_requirement            = 4
|level2                                  = True
|level2_level_requirement                = 3
|level2_dexterity_requirement            = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_dexterity_requirement            = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_dexterity_requirement            = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_dexterity_requirement            = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_dexterity_requirement            = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_dexterity_requirement            = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_dexterity_requirement            = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_dexterity_requirement            = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_dexterity_requirement           = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_dexterity_requirement           = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_dexterity_requirement           = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_dexterity_requirement           = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_dexterity_requirement           = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_dexterity_requirement           = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_dexterity_requirement           = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_dexterity_requirement           = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_dexterity_requirement           = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_dexterity_requirement           = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_dexterity_requirement           = 157
|release_version                         = 0.3.0
}}

Projected Mirage is a persistent buff Meta skill. Upon performing a dodge roll, a mirage is created from where you dodge rolled. The mirage will attack enemies using the socketed ranged attack.

## Skill functions and interactions
The mirage copies your gear and skills at the time it is created, which then attacks enemies near it with the ranged attack gems slotted into it.

### Cooldown
The cooldown on the mirage is affected by the Cooldowns Recovery stat, e.g. equipping Cooldown Recovery I into Mirage Deadeye reduces the 10s cooldown down to 8s. Similarly, skill Duration effects affect mirages total lifetime. There is no limit to the amount of active mirages per player.

### Uses
Uses of the mirage's attack skills are reset whenever it is spawned. As an example, a mirage equipped with Explosive Grenade or Hailstorm Rounds skills comes ready with the full amount of shots, while a mirage with Freezing Salvo would not firee, since that skill does not come pre-charged with uses. When the mirage runs our of shots for a grenade skill, it will try to reload its weapon. However, it's often too short-lived to finish the reload and fire a second salvo. So when using grenade skills, it is often preferable to run other skills with it to improve the mirage's uptime. 

When multiple attack skill gems are socketed into the gem, the mirage will alternate between the two skills. If a skill with uses is available, the mirage will prefer to use it up first, until it has no more uses.

### Gem mechanics
Skills that leave behind persistent effects like Lightning Rod, fired by the mirage, do not interact with the player's Lightning Arrows. This is currently considered a bug. 

However: Mirages are able to interact with persistent effects left behind by the player, e.g. the player uses the Lightning Rod skill, activating the mirage skill socketed with Lightning Arrow, which it then fires on an enemy and then chains through the rods.

### Limits
Mirages have their own Limits, separate from the player. For example, Mirages can help stack additional Explosive Spears into bosses past the player's limit.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Precision I
|t1_2 = Prolonged Duration I
|t2_1 = Direstrike I
|t2_2 = Herbalism I
|t3_1 = Cool Headed
|t3_2 = Warm Blooded
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Mirage Archer: Has been renamed to Projected Mirage. Now has 20% Increased Reservation Efficiency (previously 40%).
}}
{{Version history table row|0.5.0|
* Mirage Archer and Mirage Deadeye: Can now be used with Channelled Skills, including Snipe, Plasma Blast, and Detonating Arrow.
* Fixed a bug that could cause support gems that apply to "Skills you use yourself" to apply to skills being used by clones of you, such as Mirage Archer or Feral Invocation, or to minions you summon.
* Fixed an issue that prevented Mirage Archer and Mirage Deadeye from properly rotating to follow their target while using Rapid Shot and similar Skills.
* Fixed an issue that allowed certain Skills to be socketed into Mirage Archer and Mirage Deadeye that should have been prevented.
* Fixed some unintended supportability with Mirage Archer and Deadeye for some Skills.
}}
{{Version history table row|0.4.0|
* Mirage Archer: Creating a Mirage now has a 10 second cooldown, the cooldown starts when a Mirage is created and is no longer reset by dodge rolling. You can now have multiple Mirages active at once. Mirage duration is now 5.4-6 seconds at gem levels 8-20 (previously 4.4-5).
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
