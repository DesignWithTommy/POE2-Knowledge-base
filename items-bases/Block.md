# Block
source: https://www.poe2wiki.net/wiki/Block
last_edit: 2026-10-07T16:01:43Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Articles with missing files, Combat mechanics, Pages with broken item links

{{Keyword infobox|Block}}
{{Keyword infobox|ChanceToBlock}}
Block is a type of damage mitigation that negates damage coming incoming hits. Passive chance to block can be obtained primarily from shields. Certain skills allow active methods of blocking, limited by the player's stun threshold.

## Mechanics
When a hit is blocked, all incoming damage from that hit is prevented, unless you have a modifier that causes some damage from blocked hits to be bypassed. Blocking only works against hits (including self-hitting) and does nothing against damage over time or life loss. The character can still receive debuffs such as Stun and Freeze coming from the blocked hit despite the damage being negated.

Damage mitigated by block is not considered "prevented damage" for stats such as those found on Wandering Reliquary.{{bug}}

Blocking is disabled while stunned or frozen.

### Passive block
Chance to block is applied to blockable incoming hits, such as projectiles or strikes from enemies.

When the roll for block chance succeeds, the damage will be negated. The attack can be coming from any direction, unlike active block.

Base passive block is primarily obtained from shields, though it can also be found on other equipment or granted by socketed augments, such as Barrier Quarterstaff and Legacy of Legionstride, respectively. Increases to block chance modify this value. By default, maximum block chance is capped at 50%.

Blocking a hit with passive block doesn't build up your Heavy Stun meter.

### Active block
When using certain shield/buckler skills such as Raise Shield and Parry the player will gain a directional guaranteed block. This will cause all non-unblockable hits to be blocked if the shield is facing the direction of the attacker. Passive block will still function against attacks coming from other directions.

Blocking hits through Active Block will build up your Player Heavy Stun meter. When the stun meter is full, the active block skill will be cancelled and the player will become Heavy Stunned for 3 seconds.

All other effects related to block still apply. The You take #% of damage from Blocked Hits modifier will also apply to Active Block.

### Unblockable skills
Certain monsters (usually bosses) can use attacks which cannot be blocked, which will be indicated by the enemy flashing red when used. Damage over time and other damage that does not come from a hit cannot be blocked.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%block%" OR skill_gems.gem_description LIKE "%block%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%block%" OR skill_gems.gem_description LIKE "%block%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%block%" OR skill_gems.gem_description LIKE "%block%")
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%block%" OR augments.stat_text_bonded LIKE "%block%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%block%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to block:
### Block chance
{{Query base passive skills
|where=
  passive_skill_stats.id = "block_chance_+%"
}}

### Maximum block chance
{{Query base passive skills
|where=
  passive_skill_stats.id = "additional_maximum_block_%"
}}

### Block recovery
{{Query base passive skills
|where=
  passive_skill_stats.id = "block_recovery_+%"
}}

### Miscellany
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%block%"
  AND passive_skill_stats.id NOT IN ("block_chance_+%", "additional_maximum_block_%", "block_recovery_+%")
  AND passive_skill_stats.id NOT LIKE "active_block_maximum_distance_+%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%block%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to block:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%block%"
}}

### Keystones
The following Keystones are related to block:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%block%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Damage mitigated by block is considered Prevented.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Blocking is no longer limited to Strikes and Projectiles by default. All hits that are not specifically unblockable (with the red flash) can be blocked.
* Raise Shield and Parry now require you to face the enemy that is hitting you, rather than the direction from which the hit originates. Some monster skills for which directionality is unclear have been changed to be blockable from any direction using these skills.
* Player, Minion and Monster base Maximum Block chance is now 50% (previously 75%).
* Reduced the number of increased Block Chance modifiers on Shields from 7 to 3. The highest tier modifier now has up to 30% increased Block Chance (previously 81%). These changes do not affect existing items.
}}
{{Version history table row|0.2.0|
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
}}
{{Version history table row|0.1.0d|
* Passive Block chance now applies to blockable hits from all directions, as opposed to just hits from in front.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Blocking}}
