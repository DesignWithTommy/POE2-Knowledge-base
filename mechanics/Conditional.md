# Conditional
source: https://www.poe2wiki.net/wiki/Conditional
last_edit: 2026-06-05T02:43:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{keyword infobox|Conditional}}
Conditional is a gem tag for skills which require some condition to be met before they can be used.

## Related mechanics
### Glory
{{main|Glory}}
Glory is a common resource use by certain skills. Glory is tracked separately for each skill and each skill has their own default maximum and ways to generate Glory. Glory decays after not gaining any for 15 seconds. Players cannot gain Glory while the skill that uses Glory is active, except for Banner skills.

## Related skills
The following skills have the Conditional gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Conditional")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Conditional")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Conditional" OR skill_gems.gem_description LIKE "%Condition%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%conditional%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
