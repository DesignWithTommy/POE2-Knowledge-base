# Accuracy
source: https://www.poe2wiki.net/wiki/Accuracy
last_edit: 2026-12-10T20:18:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results, Pages with broken skill links

{{Keyword infobox|Accuracy}}
Accuracy is used to hit a target with an attack, and is checked against the target's Evasion to determine that chance. Accuracy is also used to check against Deflection chance.

Player characters inherently gain 6 base accuracy per level, and 6 base accuracy for each point of dexterity.

## Mechanics
Accuracy is weighed against the target's evasion when determining if an attack hits or misses according to:

{{math|formula=
\text{Uncapped Chance to Hit} = {\text{Attacker's Accuracy}*1.25 *100 \over (\text{Attacker's Accuracy} + \text{Defender's Evasion * 0.3})}
}}

Chance to hit can not be lower than 5% but can reach 100%. The Amazon's Critical Strike notable allows chance to hit to exceed 100%. Due to the accuracy formula, the highest possible chance to hit you can have is 125%.

* Effects that state Can't be Evaded or Always Hit (e.g. Killing Palm) will raise the chance to hit to 100%, ignoring all accuracy and evasion stats of the attacker and defender respectively.
* Cannot Evade (e.g. Bramblejack) does the same, in reverse; all skills against the subject will hit regardless of accuracy. 

Spell do not benefit from accuracy. Player minions do not require accuracy and their attacks will always hit.

### Accuracy penalty
Player attacks incur an accuracy penalty based on distance from the origin of the damage to the target, with no penalty for targets within 2 metres and increasing linearly to a maximum penalty of 90% less Accuracy for targets further than 9 metres away.

Enemies do not have an accuracy penalty, but can be given one with Tactician's Stay Light, Use Cover or Vigilant View.

## Related mechanics
### Blind
Blind is a debuff that reduces the target's Evasion and Accuracy by 20% and lowers their vision radius to minimum.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%accuracy%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%accuracy%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%accuracy%"
}}

## Related unique Items
+x to Accuracy Rating 

{{Drop enabled unique item table
|where= items.stat_text LIKE "%to%Accuracy%Rating%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

+x% increased/reduced Accuracy Rating 
{{Drop enabled unique item table
|where= items.stat_text LIKE "%increased%Accuracy%Rating%" | items.stat_text LIKE "%reduced%Accuracy%Rating%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to accuracy:
### Flat accuracy rating
{{Query base passive skills
|where= (passive_skills.id = "accuracy_rating"
  OR passive_skill_stats.id LIKE "%accuracy_rating%vs%"
  OR passive_skill_stats.id LIKE "%accuracy_rating%while%"
  OR passive_skills.stat_text LIKE "%+%to%accuracy%" OR passive_skills.stat_text LIKE "%gain%accuracy%rating%equal%")
  AND passive_skill_stats.id NOT LIKE "%accuracy%+%"
}}

### Increased/decreased accuracy rating
{{Query base passive skills
|where=(passive_skill_stats.id LIKE "%accuracy_rating_+%"
  OR passive_skill_stats.id LIKE "%accuracy_rating_while%+%")
  AND passive_skill_stats.id NOT LIKE "%enemy_accuracy%"
}}

### Miscellany
{{Query base passive skills
|where=(passive_skill_stats.id LIKE "%accuracy%"
  AND passive_skill_stats.id NOT IN ("accuracy_rating", "accuracy_rating_+%", "allies_in_presence_accuracy_rating")
  AND passive_skill_stats.id NOT LIKE "%accuracy_rating_+%"
  AND passive_skill_stats.id NOT LIKE "%accuracy_rating%vs%"
  AND passive_skill_stats.id NOT LIKE "%accuracy_rating_while%+%"
  AND passive_skills.stat_text NOT LIKE "%gain%accuracy%rating%equal%")
  OR passive_skill_stats.id LIKE "%enemy_accuracy%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to accuracy:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%accuracy%"
}}

### Keystones
The following Keystones are related to accuracy:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%accuracy%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Players now gain +6 to Accuracy Rating per Level (previously +3), and each point of Dexterity now grants +6 to Accuracy Rating (previously +5).
* The Accuracy Falloff penalty now linearly interpolates from 2 metres down to 9 metres. The maximum penalty being 90% less Accuracy Rating at distances of 9 metres or further. Previously there was no maximum and at 14 metres you had 100% less Accuracy Rating.
* Player Minions now always Hit with their Attacks.
* The Evasion formula has been adjusted to lower the percentage of hits that will be evaded by a given amount of evasion.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
