# Armour
source: https://www.poe2wiki.net/wiki/Armour
last_edit: 2026-09-12T15:05:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles needing updates, Articles with missing files, Defences, Pages with broken skill links

{{About|the defensive stat|equipment classified as armour|Armour (equipment)}}

{{Keyword infobox|Armour}}

Armour is a defence that provides damage reduction to incoming physical damage from hits. The % of damage reduced depends on the size of the incoming hit relative to the armour value and cannot exceed 90%. Armour is associated with strength.

## Mechanics
Armour grants physical damage reduction, with the exact amount of damage reduction depending on the ratio of armour to the physical damage of the hit. If the armour value is significantly larger than the damage, most of the damage is prevented. If the armour value is similar to or less than the incoming damage, only a small percentage of that damage will be prevented. As a result, armour is more effective against many smaller hits rather than fewer larger hits, even if the total damage dealt would be identical. 

Armour never mitigates damage over time, as armour only applies to hits. Bleed is an ailment that deals physical damage over time that is based on the physical damage dealt by a skill before mitigation; armour will reduce the hit damage but not the damage over time. However, both the hit damage and the damage over time can be mitigated with sources of #% additional Physical Damage Reduction. The maximum total physical damage reduction from all sources is 90%.

Normally Armour only applies to physical damage; however, it can be made to apply to other damage types through items or passive skills, such as Blackbraid or Doryani's Prototype. In such cases, the armour value applies independently to each damage type. The maximum elemental or chaos damage reduction is also 90%.

Armour cannot reduce an instance of damage to below 1.

### Rule of thumb
* To prevent one third of damage (33%), you need armour 5 times the damage (e.g. 500 armour for 100 damage)
* To prevent half of damage (50%), you need armour 10 times the damage (e.g. 1000 armour for 100 damage)
* To prevent two thirds of damage (66%), you need armour 20 times the damage (e.g. 2000 armour for 100 damage)
* To prevent three quarters of damage (75%), you need armour 30 times the damage (e.g. 3000 armour for 100 damage)
* To prevent 90% of damage, you need armour 90 times the damage (e.g. 9000 armour for 100 damage)

When the damage of a hit significantly exceeds Armour, it will never prevent more damage than the armour value divided by 10 (e.g. 1000 armour will never prevent more than 100 damage at its minimum percentage prevention).

## Armour formulas
{{update|section|reason=New graphs for 0.1.1 changes}}
### Relative damage reduction
The following is the base formula that can be used to calculate the damage reduction gained from armour:

{{math|formula=
DR(A, D_{raw}) = {A \over A + 10 * D_{raw} }
}}

where A is the defender's armour rating and Draw is the raw physical damage.

#### Required armour rating
To calculate the armour rating required to mitigate a given amount of damage at a specific ratio, the following formula can be used:

{{math|formula=
A(D_{raw}, DR) = {DR * 10 * D_{raw} \over 1 - DR}
}}

### Examples
## Related mechanics
### Armour Break
{{main|Armour break}} 
Armour Break is a debuff that reduced Armour by a specified amount. When a target's Armour is broken to 0, it has Fully Broken Armour, which interact with certain mechanics. Enemies (but not players) with Fully Broken Armour also take 20% increased physical damage from hits.

### Bear form
{{main|Bear}}
While Shapeshifted into a Bear, you gain +10 Armour per character level and +30% of your Armour also applies to elemental damage.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%armour%"
  AND items.stat_text NOT LIKE "%armour%break%" AND items.stat_text NOT LIKE "%break%armour%" AND items.stat_text NOT LIKE "%broken%armour%" AND items.stat_text NOT LIKE "%armour%broken%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%armour%"
  AND items.stat_text NOT LIKE "%armour%break%" AND items.stat_text NOT LIKE "%break%armour%" AND items.stat_text NOT LIKE "%broken%armour%" AND items.stat_text NOT LIKE "%armour%broken%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%armour%"
  AND items.stat_text NOT LIKE "%armour%break%" AND items.stat_text NOT LIKE "%break%armour%" AND items.stat_text NOT LIKE "%broken%armour%" AND items.stat_text NOT LIKE "%armour%broken%"
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%armour%") AND items.class_id NOT LIKE "%Gem%"
  AND items.stat_text NOT LIKE "%armour%break%" AND items.stat_text NOT LIKE "%break%armour%" AND items.stat_text NOT LIKE "%broken%armour%" AND items.stat_text NOT LIKE "%armour%broken%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= ((items.stat_text LIKE "%armour%" AND items.stat_text NOT LIKE "+%to%armour%" AND items.stat_text NOT LIKE "%increased%armour%")
OR items.stat_text LIKE "%armour%applies%to%"
OR items.stat_text LIKE "%Rage also grants%increased Armour%")
  AND items.stat_text NOT LIKE "%armour%break%" AND items.stat_text NOT LIKE "%break%armour%" AND items.stat_text NOT LIKE "%broken%armour%" AND items.stat_text NOT LIKE "%armour%broken%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to armour:

### Base armour rating
{{Query base passive skills
|where=passive_skill_stats.id = "base_physical_damage_reduction_rating"
}}

### Increased armour
{{Query base passive skills
|where=passive_skill_stats.id = "physical_damage_reduction_rating_+%"
  OR passive_skill_stats.id LIKE "%armour_+\%%"
  OR passive_skill_stats.id LIKE "%armour_evasion_+\%%"
}}

### Armour applies to non-physical damage
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%armour%applies_to%"
  AND passive_skills.id != "armour_break16_"
}}

### Miscellany
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%armour%"
  AND passive_skill_stats.id NOT LIKE "%body_armour%"
  AND passive_skill_stats.id NOT LIKE "%armour_break%"
  AND passive_skill_stats.id NOT LIKE "%break%armour%"
  AND passive_skill_stats.id NOT LIKE "%broken_armour%"
  AND passive_skill_stats.id NOT IN ("base_physical_damage_reduction_rating", "physical_damage_reduction_rating_+%", "ignore_armour_movement_penalties")
  AND passive_skill_stats.id NOT LIKE "%armour_+\%%"
  AND passive_skill_stats.id NOT LIKE "%armour_evasion_+\%%"
  AND passive_skill_stats.id NOT LIKE "%armour%applies_to%"
  AND passive_skill_stats.id NOT LIKE "%per%armour%on_shield%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%armour%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to armour:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%armour%"
  AND passive_skills.stat_text NOT LIKE "%break%armour%"
  AND passive_skills.stat_text NOT LIKE "%broken%armour%"
  AND passive_skills.stat_text NOT LIKE "%armour%break%"
  AND passive_skills.stat_text NOT LIKE "%body armour%"
  OR passive_skills.stat_text LIKE "%of%armour%applies%"
  OR passive_skills.id = "AscendancyWarrior1Notable8"
}}

### Keystones
The following Keystones are related to armour:
{{Query keystone passive skills
|where=passive_skills.stat_text LIKE "%armour%"
   AND passive_skills.id NOT LIKE "%Atlas%"
   AND passive_skills.id != "passive_keystone_hollow_palm_technique"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* The character sheet now displays how much item armour, evasion and/or energy shield you have.
}}
{{Version history table row|0.4.0|
* Physical Damage Reduction from Armour can no longer cause a hit to deal 0 damage. This is mostly targeted at preventing cases where multi-hitting player skills could deal 0 damage to armoured monsters at very low levels. In these cases, the hit will now deal 1 damage.
}}
{{Version history table row|0.2.0f|
* Fixed a bug where players were gaining 1% of their Evasion Rating as Armour at all times. This also fixes a bug where the Iron Reflexes Keystone Passive Skill and General's Bindings Notable Passive Skill were not providing the correct amount of Armour.
}}
{{Version history table row|0.2.0|
* Armour on all monsters has been reduced by 30%.
}}
{{Version history table row|0.1.1|
* Armour has been made more effective, by approximately 15%.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki}}
