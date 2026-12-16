# Resistance
source: https://www.poe2wiki.net/wiki/Resistance
last_edit: 2026-12-10T01:57:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Pages with broken skill links

{{Keyword infobox|Resistances}}
{{Keyword infobox|MaximumResistances}}
{{Keyword infobox|OvercappedResist}}
Resistance is a form of damage reduction that reduces damage of a particular type by a percentage. Players and enemies all have a resistance stat to each of Fire, Cold, Lightning and Chaos damage, and these are raised or lowered independently. Increases to "Elemental Resistance" are applied to fire, cold and lightning but not chaos.

Resistance has a default value of 0, where it does not affect the damage taken. Maximum resistances are soft capped at 75% by default but can be increased to a hard cap of 90%. Resistance can go into the negatives, which increases damage taken.

Characters receive a -10% penalty to elemental resistance at the start of each new act after the first. By endgame, the cumulative penalty is -60% to all elemental resistances.

Honour Resistance is a stat used exclusively in Trial of the Sekhemas, and is calculated the same way.

## Mechanics
### Calculation
* {{math|formula=Final Damage = D * (100-R)/100}}

Example: being hit by 1000 fire damage, with a fire resistance of 30%, means you would take:

* {{math|formula=1000 * (100-30)/100
= 1000 * 0.7
= 700 
}} damage.

The higher your resistance gets, the more effective an increase in resistance feels in reducing damage taken. This makes increases to maximum resistance a particularly valuable stat. Going into the other direction however it means that loosing 10% resistance at a high resistance level will mean a more dramatic increase in damage taken than losing 10% resistance at low resistance levels.

Example:

* After increasing your resistance from 0% to 10 %, a hit with a 1000 base damage will deal {{math|formula=1000 * (100-10)/100
= 1000 * 0.9
= 900 
}} damage, which is equal to a 10% damage reduction being felt.

*In contrast, an increase from 60% elemental resistance ({{math|formula=1000 * (100-60)/100 = 1000 * 0.4 = 400 }} damage) to 70% resistance ({{math|formula=1000 * (100-70)/100 = 1000 * 0.3 = 300 }} damage), while still just subtracting another 100 damage from the initial hit, reduces the effective damage taken from 400 Damage at 60% to 300 Damage at 70%, meaning the felt reduction of damage is not 10%, but 25%.

### Elemental Exposure
{{main|Exposure}}
Exposure is a debuff applied to the player or an enemy that reduces their elemental resistance (by default -30% for 4 seconds), which can result in negative resistance values.

### Curses
{{main|Curses}}
Elemental Weakness and Despair applies a curse debuff which lowers elemental or chaos resistance, respectively. Curses can stack with exposure and other debuffs that lower resistance, but there is a default curse limit of one. Note that debuffs from both exposure and curses affect uncapped resistance, regardless of maximum resistance. 

Example: A player with 150% uncapped fire resistance and a maximum resistance of 75% would have their effective resistance unchanged after being hit with with -40% from the flammability curse, since the remaining 110% is still enough to reach maximum resistance.

### Inverted resistance
Certain effects (e.g. Rakiata's Flow) treat resistance values as if it were inverted. This is equivalent to multiplying the target's resistance value by -1. For example, if a target had 60% fire resistance, it would be treated as having -60% fire resistance. Conversely, negative resistances will be inverted into positive resistances, which can result in damage loss.

### Resistance penetration
{{main|Penetration}}
Having Penetration in a damage type reduces the effective resistance of enemies you damage with that type, thus increasing the damage they take. It stacks with exposure and curse debuffs, but is applied last and is only effective against positive resistances; it has no effect once the effective resistance is 0 or negative. In exchange, it affects both maximum resistance and uncapped resistance.

### Ignore resistance
Effects which cause damage to ignore enemy resistances will calculate damage as if the enemy had 0% of the ignored resistance, and ignores any further modifications to resistances. It does not affect the actual resistance, and does not interact with stats that care about the specific resistance value.

Effects which causes you to have no resistances (Ex. The Leviathan) have the same effect.

## Elemental resistance penalties
Elemental resistance penalties apply as the player progresses further into the game. During the campaign, each subsequent act imposes a greater penalty. During the interludes and endgame, resistance penalties are applied based on the area level.

{| class="wikitable"
! Point of progression !! Penalty
|-
| Act 2 || &minus;10%
|-
| Act 3 || &minus;20%
|-
| Act 4 || &minus;30%
|-
| Act 5 || &minus;40%
|-
| Act 6 || &minus;50%
|-
| Endgame || &minus;60%
|}

## Quest rewards
The following quest rewards modify resistances:
{| class="wikitable"
|-
! Source !! Location !! Effect
|-
| Head of the Winter Wolf
(Beira of the Rotten Pack) || Clearfell (Act 1) || +10% to Cold Resistance
|-
| Sisters of Garukhan || The Spires of Deshar (Act 2) || +10% to Lightning Resistance
|-
| The Flame Core
(Blackjaw, the Remnant) || Jiquani's Machinarium (Act 3) || +10% to Fire Resistance
|-
| Fire Tattoo of Ngamahu || Halls of the Dead (Act 4) || +5% to Fire Resistance
|-
| Cold Tattoo of Tasalio || Halls of the Dead (Act 4) || +5% to Cold Resistance
|-
| Lightning Tattoo of Tawhoa || Halls of the Dead (Act 4) || +5% to Lightning Resistance
|}

## Skills
Skills that are related to resistances:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND items.stat_text LIKE "%resistance%"
   AND NOT items.stat_text LIKE "%exposure%"
   AND skill_gems.gem_tags HOLDS NOT "Totem"
}}

Skills that inflict exposure:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND items.stat_text LIKE "%exposure%"
   AND skill_gems.gem_tags HOLDS NOT "Totem"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND items.stat_text LIKE "%resistance%"
   AND skill_gems.gem_tags HOLDS NOT "Totem"
}}

## Support gems
{{Skill table
|where=items.class_id IN ("Support Skill Gem")
   AND items.stat_text LIKE "%resistance%"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Unique items
### Maximum resistance
The following unique items are associated with maximum resistances:
{{Drop enabled unique item table
|where = ( items.stat_text LIKE "%maximum fire res%"
OR items.stat_text LIKE "%maximum lightning res%"
OR items.stat_text LIKE "%maximum cold res%"
OR items.stat_text LIKE "%maximum elemental res%"
OR items.stat_text LIKE "%maximum chaos res%"
)
|stat=1
|large=1
}}

### Miscellaneous
{{Drop enabled unique item table
|where = (items.stat_text LIKE "%overcapped%resistance%"
  OR items.stat_text LIKE "%have%no%resistance%"
  OR items.stat_text LIKE "%resistance%is%zero%"
  OR items.stat_text LIKE "%resistance%is%unaffected%"
  OR items.stat_text LIKE "%lowest%resistance%"
)
OR items.name = "Doryani's Prototype"
OR items.name = "Carrion Call"
|stat=1
|large=1
}}

## Related passive skills
The following passive skills are related to resistances:
### Elemental resistances
{{Query base passive skills
|where=(passive_skill_stats.id = "base_resist_all_elements_%"
  OR passive_skill_stats.id LIKE "%resist_all_elements%"
  OR passive_skill_stats.id LIKE "%all_elemental_resistance%")
  AND passive_skill_stats.id NOT LIKE "%maximum%"
  AND passive_skill_stats.id NOT LIKE "%companion%"
  AND passive_skill_stats.id NOT LIKE "%minion%"
  AND passive_skill_stats.id NOT LIKE "%totem%"
}}

### Fire resistance
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_fire_damage_resistance_%"
}}

### Cold resistance
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_cold_damage_resistance_%"
}}

### Lightning resistance
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_lightning_damage_resistance_%"
}}

### Chaos resistance
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_chaos_damage_resistance_%"
}}

### Maximum resistance
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%maximum%resistance%"
  AND passive_skill_stats.id NOT LIKE "%minion%"
}}

### Minion resistance
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id LIKE "%minion%"
}}

### Companion resistance
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id LIKE "%companion%"
}}

### Totem resistance
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id LIKE "%totem%"
}}

### Miscellany
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id NOT IN ("base_fire_damage_resistance_%", "base_cold_damage_resistance_%", "base_lightning_damage_resistance_%", "base_chaos_damage_resistance_%", "reduce_enemy_elemental_resistance_%")
  AND passive_skill_stats.id NOT LIKE "%companion%"
  AND passive_skill_stats.id NOT LIKE "%minion%"
  AND passive_skill_stats.id NOT LIKE "%totem%"
  AND passive_skill_stats.id NOT LIKE "%resist_all_elements%"
  AND passive_skill_stats.id NOT LIKE "%all_elemental_resistance%"
  AND passive_skill_stats.id NOT LIKE "%maximum%"
  AND passive_skill_stats.id NOT LIKE "%companion%"
  AND passive_skill_stats.id NOT LIKE "%minion%"
  AND passive_skill_stats.id NOT LIKE "%totem%"
  AND passive_skill_stats.id NOT LIKE "%base_reduce%"
  AND passive_skill_stats.id NOT LIKE "%penetra%"
  AND passive_skill_stats.id NOT LIKE "%exposure%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id NOT LIKE "%base_reduce%"
  AND passive_skill_stats.id NOT LIKE "%penetra%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to resistances:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%resist%"
  AND passive_skill_stats.id NOT LIKE "%base_reduce%"
  AND passive_skill_stats.id NOT LIKE "%penetra%"
}}

### Keystones
The following Keystones are related to resistances:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%resist%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Resistance penalties after the end of Act 4 are applied based on area level instead of a constant penalty throughout the act.
}}
{{Version history table row|0.1.0e|
* Maps no longer have additional elemental resistance penalties inherently applied at Tier 6 and Tier 11 or higher Maps. It is now consistent across all of the Endgame.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
