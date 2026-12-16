# Culling strike
source: https://www.poe2wiki.net/wiki/Culling_strike
last_edit: 2026-12-15T05:25:47Z
categories: Combat mechanics

{{for|the support gem|Culling Strike I}}
{{keyword infobox|CullingStrike}}
Culling strike (also known as culling or cull) is a property that causes hits to instantly kill enemies that are below a certain threshold of life based on their rarity.

## Mechanics
Culling strike is an on-hit effect that automatically kills the target if their life is below a certain percentage of life before receiving damage from that hit. Damage over time cannot cull.

{| class="wikitable"
|+ Culling strike threshold
|-
! Enemy rarity  !! Cull threshold !! Effective % more DPS
|-
| {{c|normal|Normal}} || 35% || ~53.8%
|-
| {{c|magic|Magic}} || 20% || 25%
|-
| {{c|rare|Rare}}  || 10% || ~11.1%
|-
| {{c|unique|Unique}} || 5% || ~5.2%
|}

Effective % more DPS is calculated via the following formula:

{{math|formula=
\text{More DPS} = {\text{Cull Threshold} \over (1 - \text{Cull Threshold})}
}}

{{blockquote top}}
Example:
If you have 100% increased Culling Strike Threshold then you cull {{c|normal|Normal}} enemies at 70% of their Health. The effective % more DPS is then calculated as 0.7/(1 - 0.7) which is 2.3333..., or ~233% more effective DPS.
{{blockquote bottom}}

A hit that is evaded or dodged cannot cause a culling strike. Culling strike ignores any other source of damage mitigation. Culling strike ignores energy shield and guard-like effects that protect life.

Certain monsters with scripted death animations cannot be culled. 

The effect of culling strike is not considered dealing damage to the target, and will never count towards overkill damage. A hit does not need to deal damage to cull. A killing blow of any kind will count as culling the target, unless the target is immune to culling strike.

Cull threshold is always calculated based on a percentage of single-player monster life. This results in a lower relative cull threshold when monsters are affected party stat bonuses.

Monsters with any amount of Runic Ward cannot be culled.

## Related effects
* Reaper's Touch
* Decimating Strike
* Opening Blow

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%cull%" OR skill_gems.gem_description LIKE "%cull%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%cull%" OR skill_gems.gem_description LIKE "%cull%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%cull%" OR skill_gems.gem_description LIKE "%cull%")
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=
  items.stat_text LIKE "%cull%"
  OR item_stats.id LIKE "%cull%"
  OR item_stats.id LIKE "%kill_enemy_on_hit_if_under%"
|level=1
|stat=1
|large=1
}}

## Passive skills
### Base passives
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%culling_strike%"
}}
### Ascendancy passives
{{Query ascendancy passive skills
|where=
  passive_skill_stats.id LIKE "%culling_strike%" 
  OR passive_skill_stats.id LIKE "%kill_enemy_on_hit_if_under_%\%_life%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* The Culling Strike Threshold for Normal enemies is now 35% of their Maximum Life (previously 30%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki}}
