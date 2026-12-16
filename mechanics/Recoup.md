# Recoup
source: https://www.poe2wiki.net/wiki/Recoup
last_edit: 2026-06-07T21:52:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Resources

{{Keyword infobox|Recoup}}
Recoup is a stat that causes your character to recover damage taken (or prevented) from a hit as life, mana, or energy shield over a duration.

## Mechanics
In Path of Exile 2, Recoup occurs over 8 seconds by default. Recoup is normally calculated based on the damage taken after resistance from hits. Some passive nodes will instead activate recoup based on damage prevented. Each instance of recoup works independently. Damage over time effects will not activate recoup. Recoup continues even if the resource is full.

The duration of recoup can be modified by certain passive nodes. Reducing the duration of recoup will not reduce the amount recovered, instead recovering the same amount over a shorter time.

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Recoup%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to recoup:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%recoup%"
  AND passive_skill_stats.id NOT LIKE "%recoup_speed%"
}}

### Recoup speed
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%recoup_speed%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%recoup%"
|large=1
|stat_text=1
}}

### Keystones
The following Keystones are related to recoup:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%recoup%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Added 9 new Life Recoup Speed Passive Skills to the Passive Tree.
}}
{{Version history table row|0.3.0|
* Elemental damage recouped as Life and Physical Damage recouped as life now display in the Life section of the Character panel.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
