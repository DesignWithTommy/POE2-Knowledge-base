# Poison
source: https://www.poe2wiki.net/wiki/Poison
last_edit: 2026-12-11T13:28:14Z
categories: Ailments, Articles with missing files, Pages with broken skill links

{{about|debuff|support gem|Poison (support gem)}}
{{Keyword infobox|Poison}}
Poison is a damaging ailment that deals chaos damage over time. 

__TOC__

## Mechanics
Poison deals 20% of a hit's combined physical and chaos damage dealt (before mitigation and damage taken modifiers) as chaos damage over time per second, lasting 4 seconds. This percentage is affected multiplicatively by ailment effect/magnitude. Ailment damage cannot be scaled directly; however, it can be indirectly scaled by modifying the hit damage.

Poison can stack and has a default stack limit of 1; this can be increased through various stats or modifiers. Each instance of poison has an independent duration and only the highest damage instance(s) of poisons up to your stack limit will deal damage. 

The character's poison stack limit also applies to external poison sources such as Poison Clouds. 

Poison chance depends on an explicit chance to poison.

The damage over time from poison bypasses energy shield and damages life directly.

### Necrotic Poison
Necrotic Poison is a type of poison which does not have a stack limit and can be stacked on top of regular poison. Necrotic poison cannot be made to spread to other enemies.

Poisons applied by gas clouds are necrotic poison. Only one instance of necrotic poison from gas clouds can affect a target at a time.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%poison%" OR skill_gems.gem_description LIKE "%poison%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%poison%" OR skill_gems.gem_description LIKE "%poison%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%poison%" OR skill_gems.gem_description LIKE "%poison%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%poison%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Unique Items
:Chance to Poison 
{{Drop enabled unique item table
|where= items.stat_text LIKE "%chance to poison%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

:While Poisoned
{{Drop enabled unique item table
|where= items.stat_text LIKE "%while poison%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

:Other Poison-related modifier
{{Drop enabled unique item table
|where= items.stat_text LIKE "%poison%"  
   AND NOT items.stat_text LIKE "while poisoned"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to poison:
### Chance to inflict poison
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%chance_to_poison%"
}}

### Poison magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%poison_effect_%"
}}

### Poison duration
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%poison_duration_+%" AND passive_skill_stats.id NOT LIKE "%self_poison_duration%"
}}

### Poison stacks
{{Query base passive skills
|where=
  passive_skill_stats.id = "number_of_additional_poison_stacks"
}}

### Poison mitigation
{{Query base passive skills
|where=
  passive_skill_stats.id = "self_poison_duration_+%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%poison%"
  AND passive_skill_stats.id NOT IN ("self_poison_duration_+%", "number_of_additional_poison_stacks")
  AND passive_skill_stats.id NOT LIKE "%chance_to_poison%"
  AND passive_skill_stats.id NOT LIKE "%poison_effect_%"
  AND passive_skill_stats.id NOT LIKE "%poison_duration_+%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%poison%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to poison:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%poison%"
  OR passive_skills.name = "Acidic Concoction"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Poison now has a base duration of 4 seconds (previously 2).
* Introduced Necrotic Poison, a special kind of Poison that does not count towards the maximum number of Poisons that can simultaneously affect a target (and otherwise behaves the same as regular Poison).
* Gas Clouds now always inflict a single Necrotic Poison that remains on the target for as long as they're in the cloud. They no longer repeatedly inflict new poisons while targets stay in the cloud. A target cannot be affected by multiple poisons from Gas Clouds at once.
* Removed sources of Bleeding and Poison from the Passive Skill Tree, to support the goal of these ailments being harder to inflict but more powerful. This includes sources of Incision.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
