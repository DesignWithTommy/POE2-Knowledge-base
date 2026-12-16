# Dexterity
source: https://www.poe2wiki.net/wiki/Dexterity
last_edit: 2026-12-10T20:17:41Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attributes, Pages with broken skill links

{{Keyword infobox|Dexterity}}
Dexterity (or Dex) is one of three attributes, along with Strength and Intelligence. Dexterity is required to equip most evasion rating-granting armour, as well as ranged and some melee weapons and skills. Characters gain +6 accuracy rating per dexterity.

__TOC__

## Base stats
Characters start with a certain amount of base dexterity based on their character class.

* Pure dexterity character classes (Ranger and Huntress) start with 15 Dexterity.
* Hybrid dexterity character classes (Shadow, Monk, Duelist, and Mercenary) start with 11 Dexterity. 
* All other non-dexterity character classes start with 7 Dexterity.

Dexterity provides an inherent bonus of +6 accuracy per 1 dexterity.

The following removes the inherent bonus from Dexterity. Note that effects that improves inherent bonuses from attributes such as {{psl|Enhanced Effectiveness}} does not scale these modifiers:
* {{psl|Circular Teachings}} (Heroic Tragedy): 1% increased Armour per 2 Dexterity

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%dexterity%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%dexterity%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%dexterity%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%dexterity%" OR items.stat_text LIKE "%all%attributes%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%dexterity%" OR items.stat_text LIKE "%all%attributes%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passives
There are passive skill nodes that grant additional dexterity or a combination of bonuses including dexterity.

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%dexterity%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Players now gain +6 to Accuracy Rating per Level (previously +3), and each point of Dexterity now grants +6 to Accuracy Rating (previously +5).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
