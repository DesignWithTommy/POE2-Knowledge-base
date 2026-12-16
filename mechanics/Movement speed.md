# Movement speed
source: https://www.poe2wiki.net/wiki/Movement_speed
last_edit: 2026-12-15T05:45:44Z
categories: Game mechanics

Movement speed (often referred to as MS) is a stat that determines the rate at which an entity can move. It is used to determine the player's walk/run speed, as well as the speed of a dodge roll. The base movement speed modifier of a player is treated as 0% in the Miscellaneous section of the Character screen, which can be interpreted as 100% of base movement speed.

__TOC__

## Mechanics
### Armour movement penalties
{{Keyword infobox|ArmourPenalties}}
To calculate movement speed, first the movement speed penalty must be considered. Body armours and shields have an inherent movement speed penalty that applies to base movement speed (100% by default) when equipped according to the following:

{| class="wikitable"
|+ Equipment inherent movement speed penalties
|-
! Attr. !! Item type !! Movement speed penalty
|-
|  || Pure armour body armour || -5%
|-
| 

 || Hybrid armour body armour || -4%
|-
| 

 || Non-armour body armour || -3%
|-
|  || Pure armour shield || -3%
|-
| 
 || Hybrid armour shield  || -1.5%
|-
| 

 || Non-armour shield  || 0%
|}

Other modifiers to movement speed apply to the movement speed value after penalties. For example, boots with 20% increased Movement Speed on a character wearing an energy shield body armour will have a movement speed of:

{{math|(100 - 3) * 1.2}} = {{math|116.4}}

So the player will have 116.4% of base movement speed, or +16.4% Movement speed modifier.

### Movement speed penalty
Most skills allow movement during the skill animation, with a 50 or 70% less movement speed penalty, depending on the skill. Effects which decrease movement speed penalty will allow you to move faster while using these skills.

## Related effects
### Buffs
* Onslaught grants 10% increased Movement Speed.
* Tailwind grants 1% increased Movement Speed per stack.

### Debuffs
Slows reduce movement speed by varying amounts.

### Other
* Sprinting increases the player character's movement speed by 50%.
* While in Werewolf form, moving for 1 second or sprinting makes your character run on all four legs, grants 30% increased Movement Speed except while sprinting. Using a skill will cause you to stand on two legs.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%movement%speed%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%movement%speed%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%movement%speed%"
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%movement%" OR augments.stat_text_bonded LIKE "%movement%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Unique items
{{Drop enabled unique item table
|where = items.explicit_stat_text LIKE "%movement speed%" AND items.class != "Boots"
|stat=1
|large=1
}}

## Related passive skills
The following passive skills are related to movement speed:

### Movement speed
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_movement_velocity_+%"
  OR (passive_skill_stats.id LIKE "%movement_speed_%+%" AND passive_skill_stats.id NOT LIKE "%movement_speed_penalty%+%" AND passive_skill_stats.id NOT LIKE "%minion_movement_speed_%+%")
}}

### Movement speed penalty
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%movement_speed_penalty%+%"
  OR passive_skill_stats.id = "ignore_armour_movement_penalties"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%movement_velocity%" OR passive_skill_stats.id LIKE "%movement_speed%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to movement speed:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%movement speed%"
}}

## Footnotes
## Version history
{{Version history table header }}
{{Version history table row|0.5.0|
* All Command Skills now have a 50% movement speed penalty during skill use (previously 70%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
