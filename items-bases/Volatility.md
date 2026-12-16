# Volatility
source: https://www.poe2wiki.net/wiki/Volatility
last_edit: 2026-12-08T14:10:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Historical game content, Item tables without results

{{Historical content|Volatility and all related skills were removed in Version 1.0.0.}}
{{for|the support gem|Volatility (support gem)}}
{{keyword infobox|Volatility}}
Volatility is a status effect. When Volatility expires, the affected target take 100 physical damage per stack of Volatility you had on you and gain 1% of damage as extra chaos damage per stack for 10 seconds.

## Mechanics
Volatility by itself has no inherent effects. Volatility lasts 4 seconds and gaining any Volatility will refresh the duration (even at maximum stacks). There is a cooldown of 0.1 seconds between gaining stacks of Volatility.

Volatility is capped at 200 stacks by default. Controlled Chaos will change the limit to 30, overriding other modifiers to this maximum.

If the player character dies through taking damage from Volatility, the following text will be output to the chat as a death message: {{c|normal| has detonated.}}

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%volatility%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%volatility%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%volatility%"
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%volatility%"
|large=1
|base_item=1
|level=1
|stat=1
}}

* Vaal cultivated Dream Fragments: {{ml|UniqueMutatedVaalVolatilityDamageTakenAsColdPercent}}
* Vaal cultivated Seed of Cataclysm {{ml|UniqueMutatedVaalVolatilityOnCritChance}}

## Related passive skills
The following passive skills are related to volatility:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%volatility%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to volatility:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%volatility%"
}}

### Undying Hate passive skills
item_name=Undying Hate can transform notable passives in its radius into the following passives related to volatility:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "AbyssJewel%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%volatility%"
|large=1
|stat_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Volatility buff is no longer obtainable. All sources of it have been removed, and support gems relating to it will be deleted upon logging in.
}}
{{Version history table row|0.3.0|
* Effects which set a maximum for Volatility now properly do so instead of being additive with the default cap of 200.
}}
{{Version history table row|0.2.0e|
* (Hotfix 4) The maximum number of Volatility stacks is now 200. This is additive with the Passive Skill Tree Notable 'Controlled Chaos'. This is a stop-gap fix to temporarily prevent abuse cases that were infinitely stacking Volatility to gain absurd amounts of damage, we will be doing a more final fix at a later time.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}
