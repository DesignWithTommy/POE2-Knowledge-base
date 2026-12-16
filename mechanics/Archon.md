# Archon
source: https://www.poe2wiki.net/wiki/Archon
last_edit: 2026-12-10T12:25:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Buffs

{{Keyword infobox|Archon}}
Archon is a category of buffs aligned to caster or minion archetypes.

## Mechanics
Archon buffs last 10 seconds. You cannot gain a Archon buff while you already have one and there is a 20 second recovery period before you can gain an Archon buff again after it expires. Modifiers to Archon recovery period expiry will affect the actual time it takes to before an Archon buff can be gained again, but it will still visually display a counter from 20 seconds on the buff itself.

### Elemental Archon
{{Keyword infobox|ElementalArchon}}
Elemental Archon grants the following:
* 25% more Elemental Damage with Spells
* Cannot deal Non-Elemental Damage with Spells
* Hits with Spells cause 100% more Freeze Buildup
* Spells have 100% more Flammability Magnitude
* Hits with Spells have 100% more Shock chance

### Nature's Archon
{{Keyword infobox|NatureArchon}}
Nature's Archon grants the following:
* 25% more Damage with Plant Skills
* Plants have a 100% chance to immediately Overgrow
* 200% more Skill Effect Duration of Plant Skills
* Plant Skills have +2 to Limit

### Archon of Undeath
{{Keyword infobox|UndeadArchon}}
Archon of Undeath grants the following:
* 25% more Undead Minion Damage
* 100% increased Cooldown Recovery Rate for Undead Minion Command Skills
* Temporary Minion Skills have 100% more Limit of Minions summoned

When you gain Archon of Undeath all of your Persistent Undead Minions are revived.

### Archon of Chayula
Archon of Chayula grants the following:
* 20% more Physical and Chaos damage
* 25% chance to Wither enemies for 4 seconds on Hit
* Trigger Chayula's Will every 3 seconds

Chayula's Will summons a chaos tornado that chases down enemies to rapidly deal damage and slow them.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%Archon%" OR skill_gems.gem_description LIKE "%Archon%")
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%Archon%" 
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to Archon buffs:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%archon%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%archon%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to Archon buffs:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%Archon%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Archon of Undeath buff now grants 25% more Undead Minion Damage (previously Minion Damage), 100% increased Cooldown recovery for Undead Minion Command Skills (previously 200% more Cooldown Recovery Rate for Command Skills), and Temporary Minion Skills have 100% more Limit of Minions summoned (unchanged).
}}
{{Version history table row|0.5.0|
* Archon Buffs are no longer inherently lost when you attack. This is now a property of Elemental Archon specifically.
* Added a new Archon of Undeath cluster to the Witch/Sorceress area of the Passive Tree.
* Added Nature's Archon.{{Undocumented}}
}}
{{Version history table row|0.4.0|
* All instances of gaining Flame, Ice and Lightning Archon have been changed to gain Elemental Archon, to better support builds using multiple Elements. Archon related passives on the tree have been adjusted accordingly and condensed.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}
