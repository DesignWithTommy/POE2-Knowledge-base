# Strength
source: https://www.poe2wiki.net/wiki/Strength
last_edit: 2026-05-26T15:43:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attributes, Pages with broken skill links

{{Keyword infobox|Strength}}
Strength (or Str) is one of three attributes, along with Intelligence and Dexterity. Strength is required to equip most armour-granting armour, as well as most melee weapons, sceptres, and their associated skills. Characters gain +2 maximum life per strength.

__TOC__

## Base stats
Characters start with a certain amount of base strength based on their character class.

* Pure strength character classes (Marauder and Warrior) start with 15 Strength.
* Hybrid strength character classes (Templar, Druid, Duelist, and Mercenary) start with 11 Strength. 
* All other non-strength character classes start with 7 Strength.

Strength provides an inherent bonus of +2 maximum life per 1 strength.

The following removes the inherent bonus from Strength. Note that effects that improves inherent bonuses from attributes such as {{psl|Enhanced Effectiveness}} does not scale these modifiers:
* {{psl|Black Scythe Training}} (Heroic Tragedy): 1% increased Energy Shield per 2 Strength
* Iron Grip (Irongrasp): 1% increased Projectile Attack Damage per 2 Strength
* Iron Will (Irongrasp): 1% increased Spell Damage per 2 Strength

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%strength%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%strength%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%strength%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%strength%" OR items.stat_text LIKE "%all%attributes%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%strength%" OR items.stat_text LIKE "%all%attributes%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passives
There are passive skill nodes that grant additional strength or a combination of bonuses including strength.

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%strength%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
