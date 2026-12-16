# Covered in Oil
source: https://www.poe2wiki.net/wiki/Covered_in_Oil
last_edit: 2025-12-16T16:04:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results

{{status
| name                   = Covered in Oil
| type                   = Debuff
| description            = Movement speed Slowed and inflicted with Fire Exposure.
Burning ground or Detonator Skills are guaranteed to Ignite.
}}
{{keyword infobox|Oil}}

Covered in Oil is a debuff that causes Movement speed Slowed and inflicted with Fire Exposure.
Burning ground or Detonator Skills are guaranteed to Ignite.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%oil%")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%oil%")
  AND (items.stat_text NOT LIKE "%boil%")
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}
