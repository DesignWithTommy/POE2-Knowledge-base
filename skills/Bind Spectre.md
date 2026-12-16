# Bind Spectre
source: https://www.poe2wiki.net/wiki/Bind_Spectre
last_edit: 2026-12-09T13:33:36Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Intelligence skill gems, Item tables without results, Minion skill gems, Persistent skill gems

{{Item
|rarity_id                               = normal
|name                                    = Bind Spectre
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gems/SkillGemBindSpectre
|help_text                               = Skills can be managed in the Skills Panel.
|intelligence_percent                    = 100
|gem_tags                                = Minion, Persistent
|gem_tier                                = 7
|skill_id                                = BindSpectrePlayer
|gem_description                         = Capture the spirit of a defeated monster, transforming this gem to instead allow you to summon the monster's ghost as a Reviving Minion.
|active_skill_name                       = Bind Spectre
|cast_time                               = 3.0
|static_cost_types                       = Mana
|quality_type1_weight                    = 1
|quality_type1_stat_text                 = Minions deal (1-20)% more damage
|quality_type1_stat1_id                  = active_skill_minion_damage_+%_final
|quality_type1_stat1_value               = 1000
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_deal_no_damage
|static_stat1_value                      = 1
|static_stat2_id                         = spell_maximum_action_distance_+%
|static_stat2_value                      = -82
|static_stat3_id                         = usable_with_talisman
|static_stat3_value                      = 1
|stat_text                               = 
|level1                                  = 1
|level1_level_requirement                = 0
|level1_intelligence_requirement         = 0
|level1_cost_amounts                     = 22
|level2                                  = 2
|level2_level_requirement                = 3
|level2_intelligence_requirement         = 9
|level2_cost_amounts                     = 25
|level3                                  = 3
|level3_level_requirement                = 6
|level3_intelligence_requirement         = 14
|level3_cost_amounts                     = 28
|level4                                  = 4
|level4_level_requirement                = 10
|level4_intelligence_requirement         = 21
|level4_cost_amounts                     = 32
|level5                                  = 5
|level5_level_requirement                = 14
|level5_intelligence_requirement         = 28
|level5_cost_amounts                     = 35
|level6                                  = 6
|level6_level_requirement                = 18
|level6_intelligence_requirement         = 35
|level6_cost_amounts                     = 38
|level7                                  = 7
|level7_level_requirement                = 22
|level7_intelligence_requirement         = 41
|level7_cost_amounts                     = 42
|level8                                  = 8
|level8_level_requirement                = 26
|level8_intelligence_requirement         = 48
|level8_cost_amounts                     = 45
|level9                                  = 9
|level9_level_requirement                = 31
|level9_intelligence_requirement         = 57
|level9_cost_amounts                     = 49
|level10                                 = 10
|level10_level_requirement               = 36
|level10_intelligence_requirement        = 65
|level10_cost_amounts                    = 53
|level11                                 = 11
|level11_level_requirement               = 41
|level11_intelligence_requirement        = 74
|level11_cost_amounts                    = 57
|level12                                 = 12
|level12_level_requirement               = 46
|level12_intelligence_requirement        = 82
|level12_cost_amounts                    = 61
|level13                                 = 13
|level13_level_requirement               = 52
|level13_intelligence_requirement        = 92
|level13_cost_amounts                    = 65
|level14                                 = 14
|level14_level_requirement               = 58
|level14_intelligence_requirement        = 103
|level14_cost_amounts                    = 70
|level15                                 = 15
|level15_level_requirement               = 64
|level15_intelligence_requirement        = 113
|level15_cost_amounts                    = 74
|level16                                 = 16
|level16_level_requirement               = 66
|level16_intelligence_requirement        = 116
|level16_cost_amounts                    = 79
|level17                                 = 17
|level17_level_requirement               = 72
|level17_intelligence_requirement        = 126
|level17_cost_amounts                    = 84
|level18                                 = 18
|level18_level_requirement               = 78
|level18_intelligence_requirement        = 137
|level18_cost_amounts                    = 89
|level19                                 = 19
|level19_level_requirement               = 84
|level19_intelligence_requirement        = 147
|level19_cost_amounts                    = 94
|level20                                 = 20
|level20_level_requirement               = 90
|level20_intelligence_requirement        = 157
|level20_cost_amounts                    = 99
|release_version                         = 0.2.0
}}

Bind Spectre is a minion spell that can turn the corpse of almost any non-unique monster into a permanent minion. Doing so will convert this gem into an account-bound gem called {{c|gem|Spectre: }} with the same level and quality. This new gem can also be referred to as Summon Spectre.

## Skill functions and interactions
### Bind Spectre Gem mechanics
Equipping the bind spectre skill will allow you to assign the skill to your action bar. Attempting to use the skill near enemy corpses will cause tooltips to appear above each corpse showing the name and reservation cost of each potential spectre. Selecting one of those corpses will then cast the skill, transforming the Bind Spectre gem into a Summon Spectre gem bound to that monster.

### Summon Spectre Gem mechanics
Summon Spectre has a spirit reservation that varies depending on the power of the monster that was bound. The quality of this gem is changed to Minions deal 0-20% more Damage.

Summon Spectre is account-bound; this prevents the item from being traded to or picked up by other players. It can still be stored in your stash and transferred to your other characters.

Disenchanting the gem via a vendor will clear the stored monster from the gem, returning you a fresh Bind Spectre.

Summon Spectre gems can be levelled up by using an page=Uncut Skill Gem then clicking either "Equipped Gems" or "All Gems"; the skill will appear at the top of the list as an unranked gem.

## Gem level progression
{{Skill progression}}

## Recommended support gems
### Summon Spectre
{{Recommended support gems
|t1_1 = Elemental Army
|t1_2 = Last Gasp
|t1_3 = Meat Shield I
|t3_1 = Feeding Frenzy I
|t3_2 = Muster
|t4_1 = Crazed Minions
|t4_2 = Hulking Minions
|t5_1 = Minion Mastery
}}

{{Item acquisition}}

{{Alternate skill effect list}}

## Popular spectres
A community-published guide can be found here: [https://poe2spectrewiki.com/ website]/[https://www.reddit.com/r/PathOfExile2/comments/1jo15st/spectres_i_will_create_a_youtube/ reddit link]/[https://docs.google.com/spreadsheets/d/1oadXSCHczpyCgRxzTk3nRBeeOLlefZAzKM3ijwmWevY/edit?gid=0#gid=0 spreadsheet]/[https://www.youtube.com/playlist?list=PLhZewmbrbnizmuLhCPq_jHLXrwVdx7tKy YouTube playlist]

### DPS spectres
{| class="wikitable" style="text-align: center;"
|-
!Spectre !! Spirit !! Location !! Notes
|-
|Vaal Guard (Grenade) || 50 || Utzaal || Always uses grenades with 20% phys to fire conversion. Also creates Oil which applies -10% Fire Exposure and 25% movement speed slow which can be detonated by the grenades.
|-
|Priest of the Sun || 100 || Temple of Kopec || Uses Firebolt, Solar Orb, and a fire laser skill.
|-
| Doryani's Elite (Lightning) || 70 || The Black Chambers || Fires decelerating orb projectiles that explode dealing lightning damage. Also summons exploding skitterbots.
|-
| Quill Crab || 40 || Untainted Paradise || Uses mortar projectiles with 40% phys to cold conversion. Can chill. Has two variants.
|}

### Support spectres
{| class="wikitable" style="text-align: center;"
|-
!Spectre !! Spirit !! Location !! Notes
|-
|Azak Fledgling || 50 || The Azak Bog || Fires 3 barrage-style projectiles that poison. Multishot I and Corrosion allows it to fire 9 consecutive projectiles that poison and break armour.
|-
|Venomous Crab || 40 || Hunting Grounds || Fires barrages of projectiles that can poison. Enables Corrosion and Armour Break I.
|-
|Vaal Embalmed Bearer || 60 || The Molten Vault || Carries a banner that deals a small amount of physical damage over time and grants 3% life regeneration in a large area.
|-
|Serpent Shaman || 100 || Keth || 4 sec Vulnerability with 5 sec CD. Poor visibility from blood explosion skill.
|-
|Ribrattle || 40 || Freythorn || Must use Freythorn variant, not from Mastodon Badlands/Bone Pits. Applies random curse aura - 22% Temporal Chains, 30% Despair, 20% Enfeeble. Enfeeble is stronger than gem version. Randomizes between areas or when summoned. Ignores curse limits.
|-
|Gargoyle Demon || 100 || The Manor Ramparts || Has max block and very high life regeneration (1k+).
|}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Spirit required to summon spectres has been reduced by up to 35% for monsters with lower life and damage, scaling to no change for monsters with very high life and damage.
}}
{{Version history table row|0.4.0|
* The Frozen Mandibles monster can once again no longer be bound as a Spectre or Tame Beast.
* Buffed Summon Spectre variants of certain monsters in each Act and their Endgame variants. Further details on which monsters have been adjusted will be posted separately prior to release.
}}
{{Version history table row|0.3.1b|
* Fixed a bug where Minion Instability was able to trigger on Spectres that had been removed after weapon swapping.
}}
{{Version history table row|0.3.0b|
* Abyssal Monsters can now be bound as Spectres.
* One-time Rare Monsters found in the Campaign no longer have their fixed hidden modifiers when used as tamed beasts, or spectres.
* Fixed a bug where Spectres and Tamed Beasts could benefit from the out-of-combat life regeneration common to all persistent minions while in combat.
* (Hotfix 2) Frozen Mandible Monsters can once again be Bound as a Spectre.
* (Hotfix 2) Fixed a bug where some Monster Spectres did not have the correct collision size.
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* You can no longer socket multiple copies of the same Skill Gem into your main skill sockets. Skills not granted by gems and skills socketed into Persistent Buff Skill Gems do not count towards this limit. You can still have multiple copies of Spectres or Tamed Beasts, but only one of each kind of monster.
* Bind Spectre: Quality now provides Minions deal 0-20% more Damage, instead of 0-10% reduced Reservation for summoning Spectres.
* The Spirit Cost of Spectres has been adjusted such that Spectres with high Spirit Costs are generally cheaper, while some of the cheaper Spectres are now more costly.
* Spectres and Tamed Beasts now deal 25% more Damage at all Gem levels.
}}
{{Version history table row|0.2.0f|
* Fixed a bug where capturing or releasing a spectre or tamed beast with a Corrupted skill gem would cause the gem to lose Corruption.
* Fixed a bug where Corruption modifiers to the level of Bind Spectre or Tame Beast Gems could be lost upon binding or taming.
* (Hotfix 4) Temporarily disabled the Vile Vulture as a Spectre.
* (Hotfix 6) Fixed a bug where spectres could spawn in towns.
* (Hotfix 6) Temporarily disabled the Gilded Beetle as a Spectre.
}}
{{Version history table row|0.2.0e|
* Disenchanting a Bind Spectre or Tame Beast gem will unbind them, allowing you to use them again.
}}
{{Version history table row|0.2.0d|
* (Hotfix 1) Temporarily disabled the Treant Foulspawn as a Spectre.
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
* (Hotfix 4) Monsters spawned from Strongboxes can no longer be Spectred.
* (Hotfix 4) Forsaken Miners that have minecarts no longer explode instantly when being summoned as a Spectre.
* (Hotfix 7) Temporarily disabled Volatile Boar as a Spectre, until we can make it not repeatedly explode without actually dying.
* (Hotfix 7) Temporarily disabled the death effect of the Bloodthief Queen as a Spectre.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{Navbox Skills}}
{{sister|poewiki=Raise Spectre}}
