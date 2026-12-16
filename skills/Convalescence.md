# Convalescence
source: https://www.poe2wiki.net/wiki/Convalescence
last_edit: 2026-12-09T13:55:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Buff skill gems, Duration skill gems, Intelligence skill gems, Item tables without results, Persistent skill gems, Spell skill gems

{{Item
|rarity_id                               = normal
|name                                    = Convalescence
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemConvalescence
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Spell, Buff, Persistent, Duration
|gem_tier                                = 4
|skill_id                                = ConvalescencePlayer
|additional_skill_ids                    = ConvalescenceActivePlayer
|gem_description                         = While active, grants a skill that you can use to instantly begin Recharging Energy Shield and gain a Buff for a duration that prevents that Recharge being interrupted. The Buff is removed at maximum Energy Shield and the skill cannot be used while Energy Shield is full.
|active_skill_name                       = Convalescence
|cast_time                               = 0.0
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_spirit_reservation_flat          = 30
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = display_skill_reserves_in_all_weapon_sets
|static_stat2_value                      = 1
|stat_text                               = Must be active in both Weapon Sets
|level1                                  = True
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level2                                  = True
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level3                                  = True
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level4                                  = True
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level5                                  = True
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level6                                  = True
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level7                                  = True
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level8                                  = True
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level9                                  = True
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level10                                 = True
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level11                                 = True
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level12                                 = True
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level13                                 = True
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level14                                 = True
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level15                                 = True
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level16                                 = True
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level17                                 = True
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level18                                 = True
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level19                                 = True
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level20                                 = True
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|release_version                         = 0.2.0
}}

Convalescence is a persistent buff skill. It grants an active skill that causes you to immediately recharge energy shield and gain a buff that prevents energy shield recharge from being interrupted. 

__TOC__

## Skill functions and interactions
Convalescence must be usable with both weapon sets in order to be activated.

### Eternal Youth
With Eternal Youth keystone allocated, using Convalescence's active skill begins the recharge of Life instead of Energy Shield. 
The "Energy Shield Recharge can not be interrupted" clause of Convalescence's buff is then translated to Life Recharge. This can be used to great effect when utilizing life to pay for skills, as normally in Path of Exile 2 any life loss (including life lost while paying costs) resets the Start of Life Recharge delay and interrupts the recharge (as per Life Recharge tooltip in Eternal Youth's description).

Convalescence retains the characteristics of "The buff is removed at maximum Energy Shield, and the skill cannot be used while Energy Shield is full"; they do not translate to Life Recharge. 
This makes it so the player is unable to use Convalescence as long as their Energy Shield is at maximum, even when they are missing unreserved life.

Unlike for Energy Shield Recharge however, it allows the player to retain the effects of Convalescence buff even after Life is fully recharged. That is, provided the player does not return to Maximum Energy Shield before the duration is up, which ends the effect of the buff as normal.

## Gem level progression
{{Skill progression
}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Clarity I
|t1_2 = Prolonged Duration I
|t2_1 = Mysticism I
|t2_2 = Second Wind I
|t3_1 = Cooldown Recovery I
|t3_2 = Prolonged Duration II
|t4_1 = Clarity II
|t4_2 = Cooldown Recovery II
|t4_3 = Second Wind II
|t5_1 = Second Wind III
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer available on the Witch page of the Spirit gemcutting menu.
}}
{{Version history table row|0.3.1|
* Persistent buff skills that must be active in all weapon sets now describe this requirement.
}}
{{Version history table row|0.3.0|
* Blink, Convalescence and Sacrifice can no longer be activated in specific weapon sets. They are now required to be active in both weapon sets, and will fail to activate if this is not possible.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
