# Ammunition
source: https://www.poe2wiki.net/wiki/Ammunition
last_edit: 2026-12-09T17:08:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags, Item tables without results, Pages with broken skill links

{{keyword infobox|Ammunition}}
Ammunition is a gem tag for Crossbow skills which require reloading.

## Related skills
The following skills have the Ammunition gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Ammunition")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Ammunition")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Ammunition")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%ammunition%" OR items.stat_text LIKE "%reload%" OR items.stat_text LIKE "%load%bolt%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to ammunition:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%ammo%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Crossbow skills have been reworked in order to make the combinations between the skills more satisfying, improving the relationship between grenades and bolts, and in general making the bolts feel more worthwhile.
* Crossbow Ammo Skills now continue to reload in the background while using another ammo skills. This makes them easier to use as a combo.
* Crossbow Ammo Skills now pay their costs on skill use (previously on reload).
}}
{{Version history table row|0.5.0|
* Crossbow Ammunition Skills now have a base cost of 0 rather than having their cost completely disabled, meaning that effects that add additional costs will now apply to them.
* Fixed a bug where reloading or switching ammunition with a Crossbow was counted as attacking.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
