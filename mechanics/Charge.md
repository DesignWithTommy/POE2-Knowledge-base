# Charge
source: https://www.poe2wiki.net/wiki/Charge
last_edit: 2026-12-11T13:26:11Z
categories: Charges

{{Keyword infobox|Charges}}
Charges are counters that are represented as glowing orbs around an entity. They are not buffs.

__TOC__

## Charge types
The three basic charges can be seen in the character menu's by default. Each charge corresponds to a different core attribute:
* Endurance charges are associated with strength.
* Frenzy charges are associated with dexterity.
* Power charges are associated with intelligence.

## Mechanics
Charges do not grant stats like buffs do. All charges have a base duration of 15 seconds that refreshes when a new charge of that type is added, and a visual effect that orbits the character.

### Maximum charges
Characters have a default maximum of three Endurance, Frenzy, and Power charges. This limit can be raised with certain passive skills and equipment. If the character would gain a charge while already at the limit for that type of charge, no additional charge will be gained. However, the duration of all charges of that type will still be reset.

### Consumption
Some skills can consume a certain type of charge to enhance or alter the skill's effects. While using these skills, charge duration timers are paused.

## Skill gems
Skill Gems that are related to non-specific charges:

{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND ((items.stat_text LIKE "%charge%" AND items.stat_text NOT LIKE "%endurance charge%" AND items.stat_text NOT LIKE "%frenzy charge%" AND items.stat_text NOT LIKE "%power charge%")
   OR (items.stat_text LIKE "%endurance charge%" AND items.stat_text LIKE "%frenzy charge%" AND items.stat_text LIKE "%power charge%"))
  AND items.stat_text NOT LIKE "%flask%charge%"
  AND items.stat_text NOT LIKE "%charges from%flask%"
  AND items.stat_text NOT LIKE "%recharge%"
  AND items.stat_text NOT LIKE "%charged%" 
  AND items.stat_text NOT LIKE "%discharge%"
  AND items.stat_text NOT LIKE "%voltaic%charge%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND ((items.stat_text LIKE "%charge%" AND items.stat_text NOT LIKE "%endurance charge%" AND items.stat_text NOT LIKE "%frenzy charge%" AND items.stat_text NOT LIKE "%power charge%")
   OR (items.stat_text LIKE "%endurance charge%" AND items.stat_text LIKE "%frenzy charge%" AND items.stat_text LIKE "%power charge%"))
  AND items.stat_text NOT LIKE "%flask%charge%"
  AND items.stat_text NOT LIKE "%charges from%flask%"
  AND items.stat_text NOT LIKE "%charm%charge%"
  AND items.stat_text NOT LIKE "%recharge%"
  AND items.stat_text NOT LIKE "%charged%" 
  AND items.stat_text NOT LIKE "%discharge%"
  AND items.stat_text NOT LIKE "%voltaic%charge%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND ((items.stat_text LIKE "%charge%" AND items.stat_text NOT LIKE "%endurance charge%" AND items.stat_text NOT LIKE "%frenzy charge%" AND items.stat_text NOT LIKE "%power charge%")
   OR (items.stat_text LIKE "%endurance charge%" AND items.stat_text LIKE "%frenzy charge%" AND items.stat_text LIKE "%power charge%"))
  AND items.stat_text NOT LIKE "%flask%charge%"
  AND items.stat_text NOT LIKE "%charges from%flask%"
  AND items.stat_text NOT LIKE "%recharge%"
  AND items.stat_text NOT LIKE "%charged%" 
  AND items.stat_text NOT LIKE "%discharge%"
  AND items.stat_text NOT LIKE "%voltaic%charge%"
}}

## Related unique items
{{Drop enabled unique item table
|where= (items.stat_text LIKE "%charge%" AND items.stat_text NOT LIKE "%endurance charge%" AND items.stat_text NOT LIKE "%frenzy charge%" AND items.stat_text NOT LIKE "%power charge%")
  AND items.stat_text NOT LIKE "%recharge%" AND items.stat_text NOT LIKE "%flask%charge%" AND items.stat_text NOT LIKE "%charm%charge%"
  AND items.stat_text NOT LIKE "%increased%charges%" AND items.stat_text NOT LIKE "%gains%charges%per second%"
  AND items.name != "Beira's Anguish" AND items.name != "Lightning Coil"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to generic charges:
{{Query base passive skills
|where= passive_skill_stats.id = "charge_duration_+%"
  OR passive_skill_stats.id = "charge_skip_consume_chance_%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to generic charges:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%charge_is_consumed%"
  OR passive_skills.name = "Advanced Thaumaturgy"
}}

### Keystones
The following Keystones are related to generic charges:
{{Query keystone passive skills
|where= passive_skills.stat_text LIKE "%charge%"
     AND passive_skills.stat_text NOT LIKE "%recharge%"
     AND passive_skills.stat_text NOT LIKE "%flask charge%"
     AND passive_skills.stat_text NOT LIKE "%charm charge%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Removed sources of Maximum Endurance, Frenzy and Power Charges from the Passive Skill Tree aside from the Notable Passive Skills that granted +2, which now instead grant +1 to Maximum of a Charge.
* Notable Passive Skills that previously had +1 Maximum Charge now instead have higher values of the other stats they were paired with.
}}
{{Version history table row|0.3.0|
* All charge-consuming skills now pause their corresponding charge's duration while in use.
}}
{{Version history table row|0.2.0|
* The Base duration for Endurance, Frenzy and Power Charges is now 15 seconds (previously 20).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
