# Flask
source: https://www.poe2wiki.net/wiki/Flask
last_edit: 2026-12-10T12:15:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Flasks, Item classes, Pages with broken skill links

{{keyword infobox|Flask}}
A flask is a item which are used to recover life and mana. Each use of a flask requires a certain amount of flask charges to be expended. Modifiers on flasks can adjust how it gains or uses its flask charges or add additional effects when used.

__TOC__

## Mechanics
There are two types of flasks: life flasks and mana flasks. When used, they will recover life or mana, respectively, over time. A player can have only one life flask and one mana flask equipped at a time unless otherwise specified.

Flask charges are gained by killing monsters, using the Well, or activating a checkpoint. The amount and chance of gaining a flask charge on kill is based on the monster's rarity. There are modifiers which modify the amount of charges gained or used. Some modifiers will cause the flask to gain charges passively over time. Unequipping a flask will remove all charges on the flask.

Flasks can only be {{c|normal|normal}}, {{c|magic|magic}} or {{c|unique|unique}}. There are no {{c|rare|rare}} flasks.

## List of life flasks
{{main|List of life flasks}}
{{:List of life flasks}}

## List of mana flasks
{{main|List of mana flasks}}
{{:List of mana flasks}}

## List of unique life flasks
{{main|List of unique life flasks}}
{{:List of unique life flasks}}

## List of unique mana flasks
{{main|List of unique mana flasks}}
{{:List of unique mana flasks}}

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%flask%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%flask%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%flask%")
}}

## Related items
### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%flask%"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.class_id NOT IN ("LifeFlask", "ManaFlask") AND items.stat_text LIKE "%flask%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to flasks:
### Flask life recovery
{{Query base passive skills
|where=
  passive_skill_stats.id IN ("flask_life_to_recover_+%", "flask_life_and_mana_to_recover_+%")
  OR passive_skill_stats.id LIKE "%flask%life%recovery%"
  OR passive_skill_stats.id LIKE "%life_recovery%from_flasks%"
}}

### Flask mana recovery
{{Query base passive skills
|where=
  passive_skill_stats.id IN ("flask_mana_to_recover_+%", "flask_life_and_mana_to_recover_+%")
  OR passive_skill_stats.id LIKE "%flask%mana%recovery%"
  OR passive_skill_stats.id LIKE "%mana_recovery%from_flasks%"
}}

### Flask charges gained
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%flask_charges_gained%"
}}

### Flask duration
{{Query base passive skills
|where=
  passive_skill_stats.id = "flask_duration_+%"
}}

### Flask charges gained per second
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%generate_x_charges_for%flasks_per_minute%"
}}

### Flask charges used
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%flask%charges_used%"
}}

### During flask effect
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%during%flask%"
  OR passive_skill_stats.id LIKE "%while%flask%"
}}

### Miscellany
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%flask%"
  AND passive_skill_stats.id NOT IN ("flask_life_to_recover_+%", "flask_mana_to_recover_+%", "flask_life_and_mana_to_recover_+%", "flask_duration_+%")
  AND passive_skill_stats.id NOT LIKE "%flask%life%recovery%"
  AND passive_skill_stats.id NOT LIKE "%life_recovery%from_flasks%"
  AND passive_skill_stats.id NOT LIKE "%flask%mana%recovery%"
  AND passive_skill_stats.id NOT LIKE "%mana_recovery%from_flasks%"
  AND passive_skill_stats.id NOT LIKE "%flask_charges_gained%"
  AND passive_skill_stats.id NOT LIKE "%generate_x_charges_for%flasks_per_minute%"
  AND passive_skill_stats.id NOT LIKE "%flask%charges_used%"
  AND passive_skill_stats.id NOT LIKE "%during%flask%"
  AND passive_skill_stats.id NOT LIKE "%while%flask%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to flasks:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%flask%"
}}

### Keystones
The following Keystones are related to flasks:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%flask%"
}}

## See also
* Charm

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* A number of changes have been made to address issues with Flasks. These are primarily motivated by noticing that characters invested into Flasks could get into situations where they were often running out of Life and Mana Flask charges during boss fights. This creates the situation where you cannot use your skills and have little choice but to respawn and try again (or die). This was particularly observed when not playing prominently powerful builds. The goal is to have investment into Flasks be more meaningful by significantly enhancing your Flasks potency and allowing for much better sustain. Investment into Flask Charge sustain should be just as good of an option as investing into Life or Mana Leech as a comparison. Specifics on these changes can be found throughout the Passive Skill Tree Changes, Skill Changes, Unique Item Changes, and Item Changes sections below.
}}
{{Version history table row|0.4.0d|
* Fixed a bug that prevented Orb of Chance being used on Life and Mana Flasks that had a non-boss drop Unique Flask on their base type.
}}
{{Version history table row|0.1.1|
* Flasks with Quality are now able to be salvaged.
* Fixed a bug where using a flask could cause the player to lose life if item stat requirements weren't met in both weapon sets.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{sister|poewiki}}
