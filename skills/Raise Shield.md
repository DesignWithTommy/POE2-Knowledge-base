# Raise Shield
source: https://www.poe2wiki.net/wiki/Raise_Shield
last_edit: 2026-12-12T15:30:09Z
categories: AoE skill gems, Attack skill gems, Base items, Channelling skill gems, Item granted skills, Melee skill gems, Pages with broken item links, Physical skill gems

{{Item
|rarity_id                               = normal
|name                                    = Raise Shield
|class_id                                = Active Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = gem, default
|metadata_id                             = Metadata/Items/Gem/SkillGemShieldBlock
|help_text                               = Skills can be managed in the Skills Panel.
|gem_tags                                = Attack, AoE, Melee, Physical, Channelling
|gem_tier                                = 0
|skill_id                                = ShieldBlockPlayer
|gem_description                         = Raise your Shield to Block all incoming Blockable hits. Release immediately after Blocking when an enemy is close to perform a Shield Bash, damaging and Stunning enemies. While your Shield is raised you cannot be Light Stunned by hits you Block, but Blocking too much damage may Heavy Stun you. You cannot Evade while your Shield is raised, but Evasion instead grants an equal chance to avoid this Heavy Stun buildup.
|active_skill_name                       = Raise Shield
|item_class_id_restriction               = Shield
|equipment_requirement                   = Armoured Shield
|cast_time                               = 1.0
|static_cost_types                       = Mana,ManaPerMinute
|static_cost_amounts                     = 0,0
|static_critical_strike_chance           = 5
|static_damage_multiplier                = 80
|static_attack_speed_multiplier          = 100
|static_attack_time                      = 0.55
|static_stat1_id                         = active_block_light_stun_threshold_+%_final
|static_stat1_value                      = 50
|static_stat2_id                         = active_skill_does_not_decay_heavy_stun_during_action
|static_stat2_value                      = 1
|static_stat3_id                         = active_skill_heavy_stun_decay_after_action_delay_ms
|static_stat3_value                      = 2000
|static_stat4_id                         = active_skill_override_turn_duration_ms
|static_stat4_value                      = 100
|static_stat5_id                         = base_minimum_channel_time_ms
|static_stat5_value                      = 250
|static_stat6_id                         = base_parry_buff_damage_taken_+%_final_to_apply
|static_stat6_value                      = 50
|static_stat7_id                         = base_skill_show_average_damage_instead_of_dps
|static_stat7_value                      = 1
|static_stat8_id                         = can_perform_skill_while_moving
|static_stat8_value                      = 1
|static_stat9_id                         = channel_skill_end_animation_duration_override_ms
|static_stat9_value                      = 35
|static_stat10_id                        = is_area_damage
|static_stat10_value                     = 1
|static_stat11_id                        = melee_strike_bonus_attack_distance
|static_stat11_value                     = 14
|static_stat12_id                        = movement_speed_+%_final_while_performing_action
|static_stat12_value                     = -50
|static_stat13_id                        = movement_speed_acceleration_+%_per_second_while_performing_action
|static_stat13_value                     = 160
|static_stat14_id                        = movement_speed_while_performing_action_locked_duration_%
|static_stat14_value                     = 50
|static_stat15_id                        = precise_cursor_targeting_uses_contact_point_height_offset
|static_stat15_value                     = 1
|static_stat16_id                        = raise_shield_base_retaliation_duration_ms
|static_stat16_value                     = 1000
|static_stat17_id                        = replace_off_hand_unarmed_attack_stats_with_shield_type
|static_stat17_value                     = 1
|static_stat18_id                        = skill_animation_duration_multiplier_override
|static_stat18_value                     = 4
|static_stat19_id                        = active_skill_hit_damage_stun_multiplier_+%_final
|static_stat19_value                     = 600
|static_stat20_id                        = always_light_stun
|static_stat20_value                     = 1
|static_stat21_id                        = global_always_hit
|static_stat21_value                     = 1
|static_stat22_id                        = off_hand_minimum_added_physical_damage_per_5_shield_armour
|static_stat22_value                     = 3
|static_stat23_id                        = off_hand_maximum_added_physical_damage_per_5_shield_armour
|static_stat23_value                     = 4
|stat_text                               = Shield Bash causes 600% more Heavy Stun buildup
Shield Bash always Light Stuns
Shield Bash Dazes if holding a Tower Shield
Shield Bash can't be Evaded
Shield Bash deals 3 to 4 Physical Damage per 5 Armour on Shield
|level1                                  = 1
|level1_level_requirement                = 0
|inventory_icon                          = Item
|skill_icon                              = Raise Shield
|drop_text                               = Granted by Armoured Shields
|is_drop_restricted                      = yes
|release_version                         = 0.1.0
}}

Raise Shield is a channelling skill granted by tower shields and crest shields that causes the user to hold their shield in front of them to block incoming attacks. Releasing the skill shortly after blocking a hit will perform a Shield Bash that deals damage and stuns enemies.

## Skill functions and interactions
The user holds their shield in front while holding this skill to maintain an "Active Block" state. While channelling Raise Shield the character moves at 25% of their original speed. Active Block functions as a directional 100% chance to block strikes and projectiles in a cone from the direction the shield is raised towards. All effects related to block will trigger when blocked by Active Block.

Passive block chance still applies while using Raise Shield for any hits not blocked by Active Block. Raise Shield grants immunity to Light Stun while active.

### Player heavy stun
Blocking hits with Raise Shield builds up the Player Heavy Stun gauge. The amount the bar fills is relative to damage and stun value of the hits. If the bar is fully filled, the player is inflicted with a Heavy Stun. Increasing the stun threshold of the character will reduce the amount the bar fills during Active Block. After not actively blocking for 2 seconds, the Stun bar will begin to passively empty itself.

Hits you block with Active Block cannot be evaded, but they will still roll for Evasion. If successful, the blocked hit will not build up any Player Heavy Stun.

### Shield bash
Releasing Raise Shield immediately after blocking a skill cause the player to perform Shield Bash, dealing attack damage in an area of effect in front of you. Shield Bash inflicts stun, and also inflicts Daze if you have a Tower Shield (pure strength shield) equipped. If a skill is blocked but the enemy is too far away to target with Shield Bash, and another enemy is within range, it will automatically target the nearby enemy instead.

## Recommended support gems
{{Recommended support gems
|t1_1 = Enduring Impact I
|t1_2 = Vanguard I
|t2_1 = Retaliate I
|t2_2 = Stun I
|t2_3 = Vanguard II
|t3_1 = Knockback
|t3_2 = Mobility
|t4_1 = Enduring Impact II
|t4_2 = Retaliate II
|t4_3 = Stun II
|t5_1 = Blind II
|t5_2 = Close Combat II
|t5_3 = Stoicism II
}}

## Related unique items
{{Drop enabled unique item table
|where = items.explicit_stat_text LIKE "%shield is raised%" OR items.explicit_stat_text LIKE "%raised shield%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%raised%" AND passive_skills.stat_text LIKE "%shield%"
}}

## See also
* {{sl|Parry}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Parry and Raise Shield now have inherent gem level scaling from level 1 to 20, previously these skills only had one level. Existing items are unaffected by this change.
}}
{{Version history table row|0.5.0|
* Parry, Shield Block and Resonating Shield no longer delay Heavy Stun buildup from decaying longer than expected.
* Fixed a bug where Blink, Parry and Raise Shield were not counted as Skill uses. This also fixes a bug where using Parry or Raise Shield did not count as Channelling.
}}
{{Version history table row|0.3.0|
* Monsters have 30% more Stun Buildup against players who have their Shield Raised, and ~12% more Stun Buildup vs players who are Parrying.
* Blocking is no longer limited to Strikes and Projectiles by default. All hits that are not specifically unblockable (with the red flash) can be blocked.
* Raise Shield and Parry now require you to face the enemy that is hitting you, rather than the direction from which the hit originates. Some monster skills for which directionality is unclear have been changed to be blockable from any direction using these skills.
}}
{{Version history table row|0.2.0f|
* You will now Shield Bash if you release Raise Shield after blocking a hit from a faraway attacker, if there is a different enemy in Shield Bash range.
* Raise Shield is now able to be supported by Concentrated Area.
}}
{{Version history table row|0.2.0c|
* Fixed a bug where Raise Shield was missing the Melee type, so could not be supported by many Support Gems that required it.
}}
{{Version history table row|0.2.0|
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
* Releasing Raise Shield immediately after blocking a skill now performs a Shield Bash that damages and stuns enemies in front of you, and also dazes them if you're using a Tower Shield.
* Added "Attack", "AoE and "Physical" gem tags.{{undocumented}}
* Raise Shield can now be supported with support gems.{{undocumented}}
* (Hotfix 4) Increased the damage area of Shield Bash from the Raise Shield Skill.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=

}}

{{Navbox Skills}}
