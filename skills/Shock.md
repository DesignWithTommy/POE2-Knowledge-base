# Shock
source: https://www.poe2wiki.net/wiki/Shock
last_edit: 2026-09-30T15:18:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Articles with missing files, Pages with broken skill links

{{status
| name                   = Shocked
| type                   = Ailment
| icon                   = Shock status icon.png
| description            ={{c|normal|}}
}}
{{Keyword infobox|Shock}}
Shock is a non-damaging lightning ailment that causes the target to take increased damage. 

__TOC__

## Mechanics
Shock grants a debuff of 20% increased Damage taken. This is additive with other damage taken modifiers.

Shock does not stack; each instance of shock has an independent duration and only the highest effect shock will apply (though there are things that change this rule, such as Stormweaver's ascendancy node Strike Twice).

The chance to apply shock depends on the damage taken by the enemy after mitigation relative to the enemy's ailment threshold. It is a base of 25% chance to apply per 100% of ailment threshold the hit deals. Unlike PoE1, critical hits do not inherently always apply ailments, but they do indirectly affect the chance to apply ailments due to critical damage bonus affecting the damage dealt.

Default shock if otherwise unspecified is 20%. This value can be increased through modifiers to effect/magnitude of shock; shock is capped at a maximum of 100%.

Base shock duration is 8 seconds on non-characters and 4 seconds on characters.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%shock%" OR skill_gems.gem_description LIKE "%shock%")
  AND items.stat_text NOT LIKE "%aftershock%" AND skill_gems.gem_description NOT LIKE "%aftershock%"
  AND items.stat_text NOT LIKE "%shockwave%" AND skill_gems.gem_description NOT LIKE "%shockwave%"
}}

## Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%shock%" OR skill_gems.gem_description LIKE "%shock%")
  AND items.stat_text NOT LIKE "%aftershock%" AND skill_gems.gem_description NOT LIKE "%aftershock%"
  AND items.stat_text NOT LIKE "%shockwave%" AND skill_gems.gem_description NOT LIKE "%shockwave%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%shock%" OR skill_gems.gem_description LIKE "%shock%")
  AND items.stat_text NOT LIKE "%aftershock%" AND skill_gems.gem_description NOT LIKE "%aftershock%"
  AND items.stat_text NOT LIKE "%shockwave%" AND skill_gems.gem_description NOT LIKE "%shockwave%"
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%shock%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%shock%" and items.stat_text NOT LIKE "%aftershock%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to shock:
### Shock chance
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%shock_%chance_%+%"
}}

### Shock magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%shock_%effect_%+%" AND passive_skill_stats.id NOT LIKE "%aftershock%"
}}

### Shock duration
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%shock_%duration_%+%"
}}

### Shock mitigation
{{Query base passive skills
|where=
  passive_skill_stats.id = "shocked_effect_on_self_+%" OR passive_skill_stats.id = "base_self_shock_duration_-%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%shock%" AND passive_skills.stat_text NOT LIKE "%aftershock%"
  AND passive_skill_stats.id NOT IN ("shocked_effect_on_self_+%", "base_self_shock_duration_-%")
  AND passive_skill_stats.id NOT LIKE "%shock_%chance_%+%"
  AND passive_skill_stats.id NOT LIKE "%shock_%effect_%+%"
  AND passive_skill_stats.id NOT LIKE "%shock_%duration_%+%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%shock%" AND passive_skill_stats.id NOT LIKE "%aftershock%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to shock:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%shock%" AND passive_skill_stats.id NOT LIKE "%aftershock%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Shock now lasts 8 seconds on non-players by default (previously 4 seconds). It still lasts 4 seconds on players.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
