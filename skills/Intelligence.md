# Intelligence
source: https://www.poe2wiki.net/wiki/Intelligence
last_edit: 2026-12-10T19:03:14Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attributes, Item tables without results, Pages with broken skill links

{{Keyword infobox|Intelligence}}

Intelligence (or Int) is one of three attributes, along with Strength and Dexterity. Intelligence is required to equip most energy shield-granting armour, as well as all caster weapons, traps, and some martial weapons, and their associated skills. 

__TOC__

## Base stats
Characters start with a certain amount of base intelligence based on their character class.

* Pure intelligence character classes (Witch and Sorceress) start with 15 Intelligence.
* Hybrid intelligence character classes (Templar, Druid, Shadow, and Monk) start with 11 Intelligence. 
* All other non-intelligence character classes start with 7 Intelligence.

Intelligence provides an inherent bonus of +2 maximum mana per 1 intelligence.

The following removes the inherent bonus from Intelligence. Note that effects that improves inherent bonuses from attributes such as {{psl|Enhanced Effectiveness}} does not scale these modifiers:
* Enfolding Dawn
* {{psl|Knightly Tenets}} (Heroic Tragedy): 1% increased Evasion Rating per 2 Intelligence

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%intelligence%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%intelligence%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%intelligence%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%intelligence%" OR items.stat_text LIKE "%all%attributes%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%intelligence%" OR items.stat_text LIKE "%all%attributes%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passives
There are passive skill nodes that grant additional intelligence or a combination of bonuses including intelligence.

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%intelligence%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
