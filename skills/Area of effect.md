# Area of effect
source: https://www.poe2wiki.net/wiki/Area_of_effect
last_edit: 2025-12-19T16:55:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Pages with broken skill links

{{keyword infobox|AoESkill}}
Area of Effect, (AoE for short), refers to skills that strike an area rather than a specific target. This area could range form a line to a cone to circle.

## Mechanics
This skill has an effect that applies to every target in its area, rather than picking specific targets. Areas of Effect that originate from a target hit by a Skill will add that target's size to their radius.

Dodge roll does not grant avoidance towards AoE attacks.

## Related skills
The following skills have the AoE gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "AoE")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "AoE")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "AoE")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%area of effect%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* (Passive tree) sources of increased Area of Effect have been lowered by approximately 25%.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
