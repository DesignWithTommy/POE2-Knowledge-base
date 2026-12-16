# Totem
source: https://www.poe2wiki.net/wiki/Totem
last_edit: 2026-12-11T10:21:39Z
categories: Allies, Gem tags, Item tables without results, Keywords, Pages with broken skill links

{{Keyword infobox|Totem}}
{{Keyword infobox|Ballista}}
Totems are structures that possess certain effects, from the ability to cast spells to summoning entities that physically attack nearby enemies.

## Mechanics
Totems are considered to be separate entities from their owner, though they use their owner's stats to calculate damage with their skills. Friendly Totems can be buffed by the player and allies, using other skills or ascendancy passive skills like the Warbringer's Answered Call.

The skill cost of totems are paid when the totem uses their skill. There is no cost associated with placing down totems. If the skill has a cooldown, they will use your cooldowns for that skill and not their own.

### Placement
*Totems are placed at the location of the cursor, at the time of skill activation.
* Totem placement speed determines the time it takes to summon the totem, and the time for a totem to emerge and start using its skills. It is a type of skill speed.
*Totems cannot be placed in places which are marked as inaccessible by the map. If summoned on such a location, they will instead be raised at the first valid point closest to where the cursor was.
*Totems require line of sight to be placed. If an object is blocking the LoS from character to cursor, the Totem is instead placed directly next to the obstructing object, on the side that is facing the character.

### Totem limit
The base maximum number of totems is 1. The totem limit can be increased by:
* Body Armour Soul Mantle (+1)
* Support gem Overabundance I or Overabundance II (+1)
* Notable Ancestral Artifice (+1 to melee attack totems) or notable Artillery Strike (+1 to ballista totems)
* Tactician's Ascendancy notable Cannons, Ready!
* Oracle's Ascendancy notable Unnamed Heartwood

The totem limit can also be increased by generic increases to skill limits, such as Idol of Uldurn or Multiplying Squalls (for Siege Ballista only).

The Ancestral Bond keystone doubles the limit, but causes each totem to reserve spirit instead.

## Related skills
The following skills have the Totem gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Totem")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Totem")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Totem")
}}

## Unique items
The following {{c|unique|uniques}} are related to totems:
{{Drop enabled unique item table
|where = items.stat_text LIKE "%totem%"
  OR items.stat_text LIKE "%+1 to limit%" 
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to totems:

### Totem damage
{{Query base passive skills
|where=passive_skill_stats.id = "totem_damage_+%"
}}

### Totem skill speed
{{Query base passive skills
|where=passive_skill_stats.id IN ("totem_skill_attack_speed_+%", "totem_skill_cast_speed_+%")
  OR passive_skill_stats.id LIKE "%totem%speed_+%_per_%"
}}

### Totem placement speed
{{Query base passive skills
|where=passive_skill_stats.id = "summon_totem_cast_speed_+%"
}}

### Totem life
{{Query base passive skills
|where=passive_skill_stats.id = "totem_life_+%"
}}

### Totem resistance/damage reduction
{{Query base passive skills
|where=passive_skill_stats.id IN ("totem_elemental_resistance_%", "totem_additional_physical_damage_reduction_%")
}}

### Miscellany
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%totem%"
  AND passive_skill_stats.id NOT IN ("totem_damage_+%", "totem_skill_attack_speed_+%", "totem_skill_cast_speed_+%", "summon_totem_cast_speed_+%", "totem_life_+%", "totem_elemental_resistance_%", "totem_additional_physical_damage_reduction_%")
  AND passive_skill_stats.id NOT LIKE "%totem%speed_+%_per_%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%totem%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to totems:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%totem%"
}}

### Keystones
The following Keystones are related to totems:
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%totem%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The costs of skills used by Totems now must be spent by the player each time they are used.
* Objects which use your skills for you, such as totems, use the cooldowns from your skill when they use them, rather than having their own independent cooldowns for using your skill. These objects can also consume your charges or infusions for those skills.
}}
{{Version history table row|0.4.0|
* Totem Placement speed now also scales the speed at which Totems emerge.
}}
{{Version history table row|0.3.0|
* In addition, we've fixed a bug where numerous supports which support skills "you use yourself" could support skills used by totems or triggered skills. These no longer do so unless they specify otherwise.
}}
{{Version history table row|0.2.0f|
* All Totem Skills now start gaining Elemental Resistances and Chaos Resistance, scaling up with Skill level, from around Gem level 13. At gem level 20 they have +75% to all Elemental Resistances and +35% to Chaos Resistances.
}}
{{Version history table row|0.2.0|
* Fixed a bug where Ballistae could target inanimate objects.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
