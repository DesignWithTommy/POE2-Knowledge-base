# Undead
source: https://www.poe2wiki.net/wiki/Undead
last_edit: 2026-12-09T16:58:06Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Monster types

Undead is a category of monsters that generally describes reanimated skeletons or corpses. Skeletons and zombies are undead.

## Skills
The following skills summon Undead minions:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (skill_gems.gem_description LIKE "%skeletal%" 
OR skill_gems.gem_description LIKE "%zombie%")
}}

## Monsters
### Unique
* Draven, the Eternal Praetor
* Asinia, the Praetor's Consort
* Tor Gul, the Defiler
* Ekbab, Ancient Steed

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%undead%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Added a new Undead type to Minion Skills that are in the Undead monster category. They are currently as follows: Raise Zombie, Soul Crystal, Summon Skeleton Arsonist, Summon Skeleton Brute, Summon Skeleton Cleric, Summon Skeleton Frost Mage, Summon Skeleton Reaver, Summon Skeleton Sniper, Summon Spectre, Summon Skeleton Storm Mage, Summon Skeleton Warrior, and Unearth.
}}
{{Version history table end}}

{{Navbox Monsters}}
{{sister|poewiki}}
