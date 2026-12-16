# Parry (shield)
source: https://www.poe2wiki.net/wiki/Parry_%28shield%29
last_edit: 2026-12-12T17:42:27Z
categories: Attack skill gems, Base items, Channelling skill gems, Duration skill gems, Item granted skills, Melee skill gems, Pages with broken item links, Physical skill gems

{{main|Parry}}
{{Item
|rarity_id                               = normal
|name                                    = Parry
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemParry
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, Melee, Physical, Duration, Channelling
|gem_tier                                = 0
|skill_id                                = ParryPlayer
|gem_description                         = Ready your Buckler to parry the next Hit you would take, Blocking the Hit and retaliating with a quick sweep that leaves enemies off balance, causing them to take massively increased Attack damage for a short duration. Parrying causes you to accumulate Heavy Stun buildup. You cannot Evade a Hit you could parry, but Evasion instead grants an equal chance to avoid this Heavy Stun buildup.
|active_skill_name                       = Parry
|item_class_id_restriction               = Buckler
|equipment_requirement                   = Bucklers
|cast_time                               = 1.0
|static_cost_types                       = Mana,ManaPerMinute
|static_cost_amounts                     = 0,0
|static_critical_strike_chance           = 5
|static_damage_multiplier                = 65
|static_attack_speed_multiplier          = 100
|static_attack_time                      = 0.75
|static_stat1_id                         = active_skill_does_not_decay_heavy_stun_during_action
|static_stat1_value                      = 1
|static_stat2_id                         = active_skill_heavy_stun_decay_after_action_delay_ms
|static_stat2_value                      = 2000
|static_stat3_id                         = active_skill_override_turn_duration_ms
|static_stat3_value                      = 100
|static_stat4_id                         = always_light_stun
|static_stat4_value                      = 1
|static_stat5_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat5_value                      = 1
|static_stat6_id                         = can_perform_skill_while_moving
|static_stat6_value                      = 1
|static_stat7_id                         = is_area_damage
|static_stat7_value                      = 1
|static_stat8_id                         = melee_strike_bonus_attack_distance
|static_stat8_value                      = 14
|static_stat9_id                         = movement_speed_+%_final_while_performing_action
|static_stat9_value                      = -50
|static_stat10_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat10_value                     = 160
|static_stat11_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat11_value                     = 50
|static_stat12_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat12_value                     = 1
|static_stat13_id                        = quality_display_base_skill_effect_duration_is_gem
|static_stat13_value                     = 1
|static_stat14_id                        = replace_off_hand_unarmed_attack_stats_with_shield_type
|static_stat14_value                     = 1
|static_stat15_id                        = stun_threshold_+%_final_while_performing_action
|static_stat15_value                     = -40
|static_stat16_id                        = global_always_hit
|static_stat16_value                     = 1
|static_stat17_id                        = active_skill_hit_damage_stun_multiplier_+%_final
|static_stat17_value                     = 400
|static_stat18_id                        = base_maximum_active_block_distance_for_non_projectiles
|static_stat18_value                     = 10
|static_stat19_id                        = base_maximum_active_block_distance_for_projectiles
|static_stat19_value                     = 15
|static_stat20_id                        = base_parry_buff_damage_taken_+%_final_to_apply
|static_stat20_value                     = 50
|static_stat21_id                        = base_parry_duration_ms
|static_stat21_value                     = 2000
|static_stat22_id                        = off_hand_minimum_added_physical_damage_per_5_shield_evasion_rating
|static_stat22_value                     = 3
|static_stat23_id                        = off_hand_maximum_added_physical_damage_per_5_shield_evasion_rating
|static_stat23_value                     = 4
|stat_text                               = Can't be Evaded
400% more Stun buildup
Can Block Damage from enemies within 1 metre
Can Block Projectile Damage from enemies within 1.5 metres
Parried Debuff makes targets take 50% more Attack Damage
Parried Debuff duration is 2 seconds
3 to 4 Added Physical Damage per 5 Evasion Rating on Buckler
|level1                                  = 1
|level1_level_requirement                = 0
|inventory_icon                          = Item
|drop_text                               = Granted by Bucklers and Targes.
|drop_enabled                            = false
|release_version                         = 0.2.0
}}
{{Keyword infobox|Parry}}
Parry is a channelling skill. This version of Parry is granted by bucklers and targes.

Using this version of Parry in Ready Stance will perform a dash that triggers the Parry on the target.

## Skill functions and interactions
{{:Parry}}

## Recommended support gems
{{Recommended support gems
|t1_1 = Prolonged Duration I
|t1_2 = Rage I
|t1_3 = Steadfast I
|t2_1 = Blind I
|t2_2 = Retaliate I
|t2_3 = Stun I
|t3_1 = Brink II
|t3_2 = Prolonged Duration II
|t3_3 = Steadfast II
|t4_1 = Culling Strike I
|t4_2 = Retaliate II
|t4_3 = Stun II
|t5_1 = Blind II
|t5_2 = Rapid Attacks III
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now scales with levels, and deals 65-171% damage at Gem levels 1-20 (previously 65% at all levels).
* Now gains Added Physical Damage based on Equipped Shield's Armour and Evasion Rating (previously was based only on Evasion Rating).
}}
{{Version history table row|0.5.0|
* Parry, Shield Block and Resonating Shield no longer delay Heavy Stun buildup from decaying longer than expected.
* Area of Effect has been changed to more closely match it's animation. No longer has bonus Attack Distance.
* Fixed an issue where Parry's description did not state that all hits can be parried, instead just mentioning strikes and projectiles.
* Fixed a bug where Blink, Parry and Raise Shield were not counted as Skill uses. This also fixes a bug where using Parry or Raise Shield did not count as Channelling.
}}
{{Version history table row|0.4.0|
* When Parrying, you now hit all enemies in an area in front of you, in addition to the enemy who instigated the Parry.
* Parry now always hits the enemy you parried, regardless of distance.
}}
{{Version history table row|0.3.1|
* Made improvements to Parry's behaviour to reduce the number of times it looks like a hit should be Parried but isn't.
* Reduced the Heavy Stun buildup a player gains when Parrying a hit by approximately 30%.
}}
{{Version history table row|0.3.0|
* Monsters have 30% more Stun Buildup against players who have their Shield Raised, and ~12% more Stun Buildup vs players who are Parrying.
* Blocking is no longer limited to Strikes and Projectiles by default. All hits that are not specifically unblockable (with the red flash) can be blocked.
* Raise Shield and Parry now require you to face the enemy that is hitting you, rather than the direction from which the hit originates. Some monster skills for which directionality is unclear have been changed to be blockable from any direction using these skills.
}}
{{Version history table row|0.2.0e|
* Parried enemies can no longer evade your attacks.
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
}}
{{Version history table end}}

## References
{{reflist|refs=

}}

{{Navbox Skills}}
