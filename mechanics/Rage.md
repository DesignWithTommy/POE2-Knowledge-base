# Rage
source: https://www.poe2wiki.net/wiki/Rage
last_edit: 2026-12-06T23:41:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Resources

{{about|the buff|the support gem|Rage I}}
{{Keyword infobox|Rage}}
Rage is a resource that grants more attack damage based on the amount and can be used as a cost for certain skills. Default maximum rage is 30. 

## Mechanics
Current Rage can be seen on a bar to the left of the mana globe. The maximum Rage a character can have by default is 30, but can be increased by items and passives. A character loses 5 Rage per second after not having gained Rage, ignored Rage cost or been hit in the past 4 seconds. Inherent Rage loss is #% slower/faster modifiers affect the amount of Rage lost per second. Rage and Darkness share the same resource maximum; if the maximum is full of both Rage and Darkness, gaining additional Rage will simultaneously cause loss of Darkness at an equivalent rate, or vice versa.

Characters gain 1% more Attack Damage for each point of Rage. Increased/decreased Rage effect will modify this bonus.

Effects which state "Every Rage also grants", such as the modifiers on Wings of Caelyn and Druidic Champion, will scale with Rage effect.

All sources of Rage gain on hit are combined into one source. There is a shared cooldown preventing you from generating Rage on Hit from more than one hit every 0.5 seconds.

Allocating Primal Hunger will nullify any bonuses granted by rage, effectively turning it into a pure resource for skills.

While in Bear shapeshift form, the character will gain an Endurance Charge for every 15 Rage spent.

Skills can have a rage cost, such as Flame Breath and from Furious Wellspring. Rage cost scales with generic cost multipliers from support gems; other effects which simply spend rage (e.g. Rageforged I) do not.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%rage%" AND items.stat_text NOT LIKE "%mirage%" AND items.stat_text NOT LIKE "%barrage%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%rage%" AND items.stat_text NOT LIKE "%mirage%" AND items.stat_text NOT LIKE "%barrage%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%rage%" AND items.stat_text NOT LIKE "%mirage%" AND items.stat_text NOT LIKE "%barrage%")
}}

## Related items
### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%rage%"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%rage%"
OR items.name = "Fury of the King"
|large=1
|level=1
|stat=1
|inherent_skills=1
}}

## Related passive skills
The following passive skills are related to rage:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%rage%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%_rage%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to rage:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%rage%"
}}

### Keystones
The following Keystones are related to rage:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%rage%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Rage regeneration now pauses rage decay similarly to other means of gaining rage. This means that your rage will never decay while it is regenerating.
* All rage spending costs have been changed to 10 rage. Rage no longer causes a visual effect on your character until you have 10 or more Rage so that you know that you can use these abilities.
* You now lose 5 rage per second if you have not taken damage or gained rage in the past 4 seconds (from 10 rage per second if not taken damage or gained rage in the past 2 seconds).
* Your current Rage is no longer displayed in your buff bar. Instead, there is now a Rage meter next to the mana globe.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}

{{Sister|poewiki}}
