# Ignite
source: https://www.poe2wiki.net/wiki/Ignite
last_edit: 2026-12-08T16:25:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Pages with broken skill links

{{status
| name                   = Ignited
| type                   = Ailment
| icon                   = Ignite status icon.png
| description            = Debuff inflicts Fire damage over time
}}
{{Keyword infobox|Ignite}}

Ignite is a damaging ailment that deals fire damage over time. Skills that deal fire damage over time deal ignite damage. Fire damage hits have chance to apply ignite based on the magnitude of Flammability on the target.

__TOC__

## Mechanics
Ignite deals 20% of a hit's fire damage dealt (before mitigation and damage taken modifiers) as fire damage over time per second, lasting 5 seconds. This percentage is affected multiplicatively by ailment effect/magnitude.

Because the damage ignites deal is not modified by player damage, and instead only modified by ignite magnitude and enemy resistances, ignites mostly depend upon the source which created the ignite to determine the ignite's damage output. The damage an ignite deals can still be indirectly modified by increasing the original source of damage which contributed to the ignite.

Ignite does not stack; each instance of ignite has an independent duration and only the highest damage instance of ignite will deal damage.

Ignite does not double-dip on enemy resistance. Ignite is applied before resistance is calculated for the igniting hit, then resistance is applied to both the hit and the ignite separately.

### Flammability
{{main|Flammability}}
The chance for hits to apply ignite depends on the total magnitude of all Flammability debuff stacks on the target, which itself is dependent on the amount of pre-mitigation fire damage dealt relative to the monster's ailment threshold. Each 1% Flammability magnitude grants 1% chance to Ignite per 5% of ailment threshold a hit deals, up to 100% Flammability magnitude. This can include other damage types if they can contribute to Ignite magnitude. Each stack of Flammability has an independent additive magnitude.

Effects which do not hit but ignite enemies as though they did (e.g. Flame Wall or Ignited Ground) also inflict Flammability but cannot ignite targets until the target reaches at least 50% Flammability magnitude. Non-ignite fire damage over time does not inflict Flammability.

Any stats which remove, consume, or grant immunity to ignite have the same effect for Flammability.

### Igniting aura effects
Igniting aura-like effects, such as Ignited ground or ignite proliferation, does not re-apply an ignite until the effect re-applies flammability after a fixed interval after the previous ignite expires (approximately 0.25 seconds). This prevents ignites from being re-applied continuously without downtime.

### Compounding ignite
{{Keyword infobox|CompoundIgnite}}
Certain skills (e.g. Incinerate, Flame Breath) causes ignite inflicted by the skill to compound. If the skill ignites an enemy already ignited by the same skill, the old instance of ignite is removed and the magnitude of the newly applied ignite gets multiplied by the number of times the ignite has been compounded.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%ignit%" OR skill_gems.gem_description LIKE "%ignit%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%ignit%" OR skill_gems.gem_description LIKE "%ignit%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%ignit%" OR skill_gems.gem_description LIKE "%ignit%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%ignit%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%ignit%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to ignite:
### Flammability magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id = "ignite_chance_+%"
}}

### Ignite magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_ignite_effect_+%" OR passive_skill_stats.id LIKE "%ignite_magnitude%+%"
}}

### Ignite duration
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%ignite_%duration_+%"
}}

### Faster ignite damage
{{Query base passive skills
|where=
  passive_skill_stats.id = "faster_burn_%"
}}

### Ignite mitigation
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_self_ignite_duration_-%" OR passive_skill_stats.id = "ignite_effect_on_self_+%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%ignite%"
  AND passive_skill_stats.id NOT IN ("ignite_chance_+%", "base_ignite_effect_+%", "faster_burn_%", "base_self_ignite_duration_-%", "ignite_effect_on_self_+%")
  AND passive_skill_stats.id NOT LIKE "%ignite_magnitude%+%"
  AND passive_skill_stats.id NOT LIKE "%ignite_%duration_+%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%ignite%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to ignite:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%ignite%"
}}

### Keystones
The following keystones are related to ignite:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%ignite%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The base duration of Ignite is now 5 seconds (previously 4 seconds).
* Ignites inflicted by skills supported by Wildfire, and other similar effects, now spread every 0.5 seconds (from 1 second).
}}
{{Version history table row|0.4.0|
* Igniting aura effects, including Ignited Ground, no longer apply infinite ignites. Instead they apply regular ignites with standard duration, and will reapply them after they expire the next time the aura applies flammability to that target (the same as if Ignite had been removed from the target).
}}
{{Version history table row|0.3.0|
* Fire Damage no longer inherently has a chance to Ignite. Instead it inflicts Flammability on the enemy based on the damage dealt. Flammability is a debuff that lasts for 8 seconds on Monsters and grants all Fire Damage against the enemy (including the hit that applied Flammability) a chance to Ignite that enemy equal to their Flammability magnitude. Flammability lasts for 4 seconds on Players.
* Multiple hits can stack up Flammability independently, meaning that a target being hit frequently and/or hard enough will consistently have 100% chance to be ignited.
* Effects which don't Hit but Ignite targets as though they did (such as from Incinerate or Ignited Ground) also inflict Flammability, but are not able to ignite targets until the target has 50% Flammability.
* Anything that removes, consumes or grants immunity to Ignite does the same for Flammability.
* These changes do not affect how ignite itself functions or is calculated once it has been applied.
* These changes also apply to any other non-fire damage that becomes capable of igniting, and to enemies. Some enemies deal non-ignite fire damage over time, which is not affected by these changes.
}}
{{Version history table row|0.2.0e|
* Spreading ignites, such as from Wildfire Support or the Cracklecreep Unique Ring, now occurs after a 1 second delay (previously 2 seconds).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
