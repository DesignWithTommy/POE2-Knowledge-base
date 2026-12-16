# Hazard
source: https://www.poe2wiki.net/wiki/Hazard
last_edit: 2026-12-08T15:13:30Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Pages with broken skill links

{{distinguish|Object}}
{{Keyword infobox|Hazard}}
Hazard is a gem tag for skills which create hazardous effects on the ground which are destroyed when enemies move through them to deal damage or apply an effect. Note that unlike objects, they do not prevent movement through them and cannot be hit.

## Mechanics
Hazards have an arming time before they can be triggered. Hazard duration only starts ticking down after the arming time.

If a hazard becomes re-armed, they will re-trigger after the arming time; their durations do not reset.

## Related skills
The following skills have the Hazard gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Hazard")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Hazard")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Hazard")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%hazard%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to hazards:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%hazard%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Adjustments have been made to existing Hazard skills:
** Hazards can now only be triggered while they are armed.
** Hazard duration now only ticks down while they are armed.
** Hazards that trigger at the end of their duration no longer ignore arming time.
** Hazards that trigger at the end of their duration now no longer reset that duration when rearming, meaning that they will trigger as soon as they are armed again.
}}
{{Version history table row|0.2.0g|
* Hazards created by Rearming will no longer count towards the maximum allowance of that Hazard type.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
