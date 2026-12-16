# Pinned
source: https://www.poe2wiki.net/wiki/Pinned
last_edit: 2026-12-09T22:39:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Pages with broken skill links

{{for|the support gem|Pin}}
{{Keyword infobox|Pinned}}
{{Keyword infobox|PrimedPin}}
Pinned is a debuff that prevents movement and knockback, negates Evasion, and is considered immobilizing a target. The target also receives a Light Stun upon being inflicted with the debuff. Pinned is usually inflicted by skills supported by the Pin support gem, or certain unique items. Pinned is not an ailment or a type of slow.

## Mechanics
Pin can be consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Pin consumed a single time, Rare enemies can have their Pin consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been consumed enough times to fully remove it.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%pin%" OR skill_gems.gem_description LIKE "%[Pin%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%pin%" OR skill_gems.gem_description LIKE "[Pin%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%pin%" AND items.stat_text NOT LIKE "%ping%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%[Pin%" OR items.stat_text LIKE "% Pin%" 
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to pinned:
{{Query base passive skills
|where= passive_skills.stat_text LIKE "%pin%" AND passive_skills.stat_text NOT LIKE "%ping%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to pinned:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%pin%" AND passive_skills.stat_text NOT LIKE "%ping%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Freeze and Pin can now be Consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Freeze or Pin Consumed a single time, Rare enemies can have their Freeze or Pin Consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been Consumed enough times to fully remove it. There are also methods available for increasing the number of times you can consume these effects.
}}
{{Version history table row|0.2.0|
* Pinned targets can no longer Evade. Pinning a target now also causes them to be Light Stunned.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
