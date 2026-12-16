# Minion
source: https://www.poe2wiki.net/wiki/Minion
last_edit: 2026-12-10T15:17:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies, Articles with missing files, Gem tags, Pages with broken skill links

{{Keyword infobox|Minion}}
Minions are allies summoned or raised by the player's skills, effects, or buffs. Minions do not benefit from modifiers to stats that affect the player character's offences or defences; only modifiers that specify or affect minions or allies will apply. 

__TOC__

## Minion categories
Minions are categorized as permanent or temporary minions.

### Permanent minions
{{Keyword infobox|Reviving}}
{{Keyword infobox|Reform}}
Permanent minions are minions that require typically require reservation of spirit. 

The types and number of permanent minions to be summoned are selected in the skill menu, after which they are summoned automatically as long as the requirements and reservation amounts are met. They cannot be summoned manually using the skill. Permanent minions will revive themselves automatically if no other allied reviving minions have died within 7.5 seconds. Whenever a reviving minion dies during this period, the timer increases (capped at total 7.5 seconds), but each subsequent death will increase the timer by less each time. The value of the added timer is scaled as revival time per minion death. So the second death is +3,75s; the third +2,5s; fourth +1,875s etc.

"Reforming" is a more stricter condition of reviving that only occurs when a permanent minion revives after the revival timer ends. Minions revived in other ways do not count as reformed.

Permanent minions are capped at 255; exceeding this number will loop back to 0. This cap is per minion type.

### Companions
{{main|Companion}}
{{Keyword infobox|Companion}}
Companions are a special type of permanent minions. Only one companion minion can be summoned at a time by default. Players can have up to two different companions via the Trusted Kinship keystone or Yriel's Fostering, while Sylvan's Effigy allows you to have any number of companions of different types.

Companions have a longer revive time of 15 seconds.

### Temporary minions
Temporary minions are minions with an upfront cost, usually mana. Temporary minions will not revive themselves on death. Some minions may persist for a specified duration, while others will persist until they are killed or overwritten. 

Some temporary minions require a corpse to be raised from.

## Mechanics
Minions that use attacks will always hit regardless of accuracy/enemy evasion values.

Minions gain more damage with hits and ailments against non-unique monsters based on the level of the skill that spawns them. The bonus starts at 3% more damage at skill level 3, scaling up to 50% at skill level 8.

### Controlling minions
Minions have different AI which affects their aggression range and skill use logic. Some minions may have options in the skill menu that allow minion aggression to be modified directly.

Minions can also be commanded manually to move to a location, target enemies, or open chests (default hotkey: {{key press|`}}). Some minions may also have Command skills which are only used when activated by the player.

### Mounts
Certain minions (i.e. Rhoa Mount) can be mounted, allowing the player to ride them. While mounting a minion, the minion becomes untargetable. All incoming damage will be directed at the player while mounting a minion.

Taking damage while riding a mount accumulates Player Heavy Stun, which decays after 2 seconds.

### Despawning
Reviving minions automatically die/despawn if they are too far away from the player, but will immediately revive without the usual timer.

## Related skills
A list of gems with the Minion gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Minion"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Minion"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND skill_gems.gem_tags HOLDS "Minion"
}}

## Related items
### Base items
{{Drop enabled base item table
|where= items.rarity_id LIKE "normal" AND (items.stat_text LIKE "%minion%" OR items.stat_text LIKE "%companion%") AND items.class_id NOT LIKE "%gem%"
OR items.name LIKE "%Rattling Sceptre%"
|large=1
|class=1
|level=1
|stat=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%minion%" OR items.stat_text LIKE "%companion%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to minions:
### Minion damage
{{Query base passive skills
|where=
  passive_skill_stats.id = "minion_damage_+%"
}}

### Minion skill speed
{{Query base passive skills
|where=
  passive_skill_stats.id IN ("minion_attack_speed_+%", "minion_cast_speed_+%", "minion_attack_and_cast_speed_+%")
}}

### Minion critical hit chance
{{Query base passive skills
|where=
  passive_skill_stats.id = "minion_critical_strike_chance_+%"
}}

### Minion critical hit damage
{{Query base passive skills
|where=
  passive_skill_stats.id = "minion_critical_strike_multiplier_+"
}}

### Minion area of effect
{{Query base passive skills
|where=
    passive_skill_stats.id = "minion_skill_area_of_effect_+%"
}}

### Minion life
{{Query base passive skills
|where=
  passive_skill_stats.id = "minion_maximum_life_+%"
}}

### Minion life regeneration
{{Query base passive skills
|where=
  passive_skill_stats.id = "minion_life_regeneration_rate_per_minute_%"
}}

### Minion resistances
{{Query base passive skills
|where=
    passive_skill_stats.id IN ("minion_elemental_resistance_%", "minion_fire_damage_resistance_%", "minion_cold_damage_resistance_%", "minion_lightning_damage_resistance_%", "minion_chaos_damage_resistance_%", "minion_maximum_all_elemental_resistances_%", "minion_base_maximum_fire_damage_resistance_%", "minion_base_maximum_cold_damage_resistance_%", "minion_base_maximum_lightning_damage_resistance_%", "minion_base_maximum_chaos_damage_resistance_%")
}}

### Minion physical damage reduction
{{Query base passive skills
|where=
    passive_skill_stats.id = "minion_additional_physical_damage_reduction_%"
}}

### Minion movement speed
{{Query base passive skills
|where=
    passive_skill_stats.id = "minion_movement_speed_+%"
}}

### Minion duration
{{Query base passive skills
|where=
    passive_skill_stats.id = "base_minion_duration_+%"
}}

### Minion revive speed
{{Query base passive skills
|where=
    passive_skill_stats.id = "minion_resummon_speed_+%"
}}

### Command skills
{{Query base passive skills
|where=
    passive_skill_stats.id LIKE "%minion%command%"
}}

### Companions
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%companion%"
}}

### Miscellany
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%minion%"
  AND passive_skill_stats.id NOT IN ("minion_damage_+%", "minion_attack_speed_+%", "minion_cast_speed_+%", "minion_attack_and_cast_speed_+%", "minion_skill_area_of_effect_+%", "minion_maximum_life_+%", "minion_life_regeneration_rate_per_minute_%", "minion_elemental_resistance_%", "minion_fire_damage_resistance_%", "minion_cold_damage_resistance_%", "minion_lightning_damage_resistance_%", "minion_chaos_resistance_%", "minion_maximum_all_elemental_resistances_%", "minion_base_maximum_fire_damage_resistance_%", "minion_base_maximum_cold_damage_resistance_%", "minion_base_maximum_lightning_damage_resistance_%", "minion_base_maximum_chaos_damage_resistance_%", "minion_additional_physical_damage_reduction_%", "minion_movement_speed_+%", "base_minion_duration_+%", "minion_resummon_speed_+%", "minion_critical_strike_chance_+%", "minion_critical_strike_multiplier_+")
AND passive_skill_stats.id NOT LIKE "%minion%command%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%minion%" OR passive_skill_stats.id LIKE "%companion%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to minions:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%minion%"
  OR passive_skills.name = "Loyal Hellhound"
  OR passive_skills.name = "Answered Call"
  OR passive_skills.name = "Living Weapon"
  OR passive_skills.name = "Unleash Hell!"
  OR passive_skills.name LIKE "%Ruzhan%"
  OR passive_skills.name LIKE "%Navira%"
  OR passive_skills.name LIKE "%Kelari%"
}}

### Keystones
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%minion%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Added a new Undead type to Minion Skills that are in the Undead monster category. They are currently as follows: Raise Zombie, Soul Crystal, Summon Skeleton Arsonist, Summon Skeleton Brute, Summon Skeleton Cleric, Summon Skeleton Frost Mage, Summon Skeleton Reaver, Summon Skeleton Sniper, Summon Spectre, Summon Skeleton Storm Mage, Summon Skeleton Warrior, and Unearth.
* Minion damage calculations have been standardised and unified, fixing a number of issues with Spectres and Tamed Beasts. Two of the bugs fixed have significant balance impacts:
** Calculations intended to set the base Physical Attack Damage of a Spectre or Tamed Beast were instead applying to all of their damage. Fixing this means that Spectres and Tamed Beasts now deal much less damage with Spells and gain much less benefit from flat added damage to Attacks — approximately 25% less at gem level 10, 55% less at gem level 20, and 70% less at gem level 30.
** High-power Minions are intended to gain more benefit from flat added Attack Damage than weaker ones. Due to an unrelated bug, this was not applying to Spectres and Tamed Beasts. This has now been fixed, which has a minor effect in most cases but significantly counteracts the previous bugfix for high-power attack Spectres and Tame Beasts. For example, Quadrillas gain 100% more added damage, and the Mighty Silverfist gains 363% more!
* Upgrading the level of a Skill that Summons Minions now explicitly states that the base stats of those Minions will be improved.
* Gem Quality of Persistent Minion gems now also applies to the skills these Minions use when commanded, instead of only affecting the Persistent skill the player uses to summon the Minion.
* Player Minions no longer occasionally move around while idle.
* Companions now have a separate Revival Timer, reviving after 15 seconds. Non-Companion Minions will continue to revive after 7.5 seconds.
}}
{{Version history table row|0.5.0|
* When Minions are removed due to resources changing (such as weapon swapping), younger (newer) Minions are now prioritised for removal over older Minions to avoid wasting Minion cooldown abilities unnecessarily.
}}
{{Version history table row|0.3.0|
* Minions now deal 3% more Damage with Hits and Ailments against non-unique monsters at skill level 3, scaling to 50% more Damage with Hits and Ailments against non-unique monsters by skill level 8.
* Player Minions now always Hit with their Attacks.
}}
{{Version history table row|0.2.0e|
* We have changed the way that minion revive timers work. When your first minion dies, it sets the revive timer to 7.5 seconds as before, but each successive minion that dies increases it by less and less (still capped to a max of 7.5 seconds). This should heavily mitigate the situation where most of your minions are dead, but the revive timer keeps resetting to 7.5 seconds over and over.
}}
{{Version history table row|0.2.0c|
* Minions have approximately 15% more Life through the early Campaign, tapering down to be unchanged by Gem Level 30 (or so).
* Gem Level 10 Minions now have 41% More Damage.
* Gem Level 15 Minions now have 50% More Damage.
* Gem Level 20 Minions now have 60% More Damage.
* Gem Level 30 Minions now have 79% More Damage.
}}
{{Version history table row|0.2.0|
* Improved the performance of summoning and reviving minions.
* Revivable Minions now spawn with their skills on cooldown. This only applies to newly summoned minions, not Minions that have just revived.
* Persistent minions granted by ascendancy passive skills will now automatically be summoned when you allocate the passive for the first time.
* Adjusted Minion Damage and Life scaling. General Damage and Life is the same early game, but lower than before at higher levels, especially past Gem level 20+.
* Direct Minions now has a 0.5 second cooldown.
}}
{{Version history table row|0.1.1c|
* Minions can now briefly squeeze through smaller gaps if they've failed to move for a short period.
}}
{{Version history table row|0.1.1|
* Reviving Minions that died from being out-of-range of you now instead immediately revive near you.
* Fixed a bug where minion objects could stretch into unwalkable terrain.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
