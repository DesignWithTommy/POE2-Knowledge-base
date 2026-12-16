# Strike
source: https://www.poe2wiki.net/wiki/Strike
last_edit: 2026-12-08T11:38:58Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Gem tags, Item tables without results, Pages with broken skill links

{{Keyword infobox|Strike}}
Strike skills are melee skills which hit a single target or all enemies with a melee's swing radius. They are not the same as slam melee skills.

## Related mechanics
### Melee Splash
{{main|Splash Damage}}
Melee Splash adds an area of effect to strike hits. It has a default radius of 1.5 metres.

### Spirit strike
{{main|Ancestral Boost}}
Spirit strikes are additional strikes that occur shortly after the user performs a strike, prioritizing enemies within a certain range. They will always occur even if no enemies are present. Spirit strikes most commonly occur due to Ancestral Boosts.

### Combo
{{main|Combo}}
Combo is a counter that accumulates whenever you hit an enemy with a strike skill, and disappears after not gaining combo for a certain time period. Certain effects can expend combo.

### Final Strike
{{main|Final Strike}}
Final Strike refers to the last attack of a multi-part strike skill.

## Related skills
The following skills have the Strike gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Strike")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Strike")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Strike")
}}

## Related unique items
The following unique items are related to Strike skills:

{{Drop enabled unique item table
|where=items.stat_text LIKE "%Strike%skill%" 
AND items.stat_text NOT LIKE "%critical%strike%" 
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to strike skills:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%melee_range%" OR passive_skill_stats.id LIKE "%melee_strike_range%"
  OR passive_skill_stats.id LIKE "%melee_splash%" 
  OR passive_skill_stats.id LIKE "%extra_target%" 
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Fixed a bug where strike skills could sometimes have their animations cancelled at unintended times. This fix was previously applied to Rake and Whirling Slash in patch 0.2.0h, but has now been applied to all strikes. Don't worry, cancelling after part 1 of Rolling Slam is fully intended and still possible!
}}
{{Version history table row|0.2.0|
* All sources of Strikes dealing Splash damage to targets now have a radius of 1.5 metres (previously 1.8 metres).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
