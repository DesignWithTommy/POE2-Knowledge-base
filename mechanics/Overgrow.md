# Overgrow
source: https://www.poe2wiki.net/wiki/Overgrow
last_edit: 2026-12-08T20:19:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

Overgrow is a game mechanic used by certain skills. When affected by an effect that triggers Overgrow, entities spawned by the skill will become enhanced.

Most skills with an Overgrow effect are found on Plant skills.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_description LIKE "%overgrow%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%overgrow%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%overgrow%"
|large=1
|level=1
|stat=1
|inherent_skills=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%overgrow%"
}}

### Keystones
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%overgrow%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
