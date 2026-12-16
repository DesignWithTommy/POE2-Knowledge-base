# Incision
source: https://www.poe2wiki.net/wiki/Incision
last_edit: 2026-12-11T13:29:16Z
categories: Debuffs, Item tables without results

{{for|the support gem|Incision (support gem)}}
{{Keyword infobox|Incision}}
Incision is a stacking debuff which adds a flat chance for hits to inflict bleeding. Each stack of Incision applies 10% chance to apply Bleeding and can stack up to 10 times. When the target becomes inflicted with Bleeding, all Incision stacks get removed.

## Related skills
The following skills are related to Incision:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%Incision%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%Incision%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%Incision%"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Incision%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%incision%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Removed sources of Bleeding and Poison from the Passive Skill Tree, to support the goal of these ailments being harder to inflict but more powerful. This includes sources of Incision.
* Can no longer be obtained.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}
