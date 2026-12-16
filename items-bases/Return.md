# Return
source: https://www.poe2wiki.net/wiki/Return
last_edit: 2025-12-20T20:58:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results

{{keyword infobox|Return}}
Return is a property that projectiles can have, causing them to return to their origin at the end of their regular travel.

This applies to arrows or bolts which have the "Reversing" property.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "returning")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%return%"
  OR items.name = "Cadiro's Gambit"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to return:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%return%"
}}
