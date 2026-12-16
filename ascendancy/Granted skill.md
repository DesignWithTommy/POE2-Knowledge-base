# Granted skill
source: https://www.poe2wiki.net/wiki/Granted_skill
last_edit: 2026-11-23T02:08:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Ascendancy active skills, Item granted skills, Item lists, Pages with broken skill links, Skills

Granted skills are skills that are granted by items or passive skills rather than from equipping skill gems.

__TOC__

## Mechanics
### Granted skills from items
When a skill is granted by an item, the skill is listed in the item's implicit modifier area. However, note that not all granted skills are considered implicit modifiers. For example, the granted skills found on The Unborn Lich (excluding Feast of Flesh) are actually prefixes.

The default level of the granted skill and the number of gem sockets the skill can have is determined by the item's item level when generated. However, the number of sockets on the skill can be modified with Jeweller's Orbs, and the skill level can be set to 20 using a Perfect Flux. These items will apply to all skills granted by that item. For a list of breakpoints, see {{section link|Gem_socket|Skills_granted_by_items_and_passive_skills}}.

Granted skills typically have their own level (and attribute) requirements; these are independent of the item's requirements to actually equip. If the character's level or attributes are insufficient to meet the skill level, it will automatically scale down to the highest skill level that can be met. The requirements of the item do not limit this downscaling.

Granted skills can only gain base quality if they are found on wands, staves, or sceptres, using an Arcanist's Etcher. Global skill level and skill quality effects apply to granted skills, however, though many item-only skills will not have quality effects.

Granted skills usually do not have a base mana cost or spirit reservation, though they can be made to do so through other sources.

#### Inherent skills
Inherent skills or inherent weapon skills are a sub-category of granted skills that are specific to the base type of the item, though this may be used interchangeably with "granted skills" at times. These are distinct from exclusive skills granted by some unique items. Some inherent skills also increases the item's attribute requirements to match the skill's attribute requirements based on skill level, if higher than the item's base requirements. It should be noted that the modifier #% reduced Attribute Requirements only affects the item's attribute requirements and does not affect the skill's attribute requirements; both must be satisfied to be able to use the skill.

* Each wand, staff, and sceptre base type grants an inherent skill that are not typically found as gems. These scale both required level and attributes based on item level. They also gain quality equal to the quality of the weapon, which can be increased using an Arcanist's Etcher.
* Each trap base type grants the inherent skill {{sl|Shrapnel Trap}}. They do not have a default attack.
* Each spear base type grants the inherent skill {{sl|Spear Throw}}. However, it is more similar to a default attack. Its level scales with player level but does not affect the required level. It can gain quality, but has no quality effects.
* Each armoured shield base type grants the inherent skill {{sl|Raise Shield}}. It does not have a skill level. It can gain quality, but has no quality effects.
* Each buckler base type grants the inherent skill {{sl|Parry}}. It does not have a skill level. It can gain quality, but has no quality effects.

### Granted skills from passives
Some skills are granted by passive skills, typically from Ascendancy notables.

Granted skills from passives cannot gain quality directly, and can only be increased through sources of local and global gem quality such as Dialla's Desire and page=Loreweave.

The level of the granted skill and the number of gem sockets the skill has is determined by the character's level. The level and number of sockets cannot be otherwise modified, e.g. via Jeweller's Orbs. For a list of breakpoints, see {{section link|Gem_socket|Skills_granted_by_items_and_passive_skills}}.

### Miscellaneous information
* page=Blink and {{sl|id=BlinkSandPlayer}} (Sands of Silk): The Sands of Silk version is permanently on, lacks the Persistent gem tag, and can store 3 cooldown uses.
* {{sl|id=LightningBoltPlayer}} (Voltaic Staff) and {{sl|id=UniqueBreachLightningBoltPlayer}} (Choir of the Storm): The Choir of the Storm version has a 0.5 second cooldown, has the Trigger gem tag, and can store 5 cooldown uses.

## Lists of items granting skills
The following lists do not include items granting only the Raise Shield, Parry, or Spear Throw skills, which are granted by all shields, bucklers, and spears. 

### Base types granting skills
{{Drop enabled base item table
|tables=inherent_skills
|join=items._pageID=inherent_skills._pageID
|where= inherent_skills.inherent_skills_text IS NOT NULL
    AND inherent_skills.inherent_skills_ids HOLDS NOT "ShieldBlockPlayer"
    AND inherent_skills.inherent_skills_ids HOLDS NOT "ParryPlayer"
    AND inherent_skills.inherent_skills_ids HOLDS NOT "SpearThrowPlayer"
|level=1
|inherent_skills=1
|orderBy=class_id DESC, required_level ASC
}}

### Unique weapons granting skills
{{Drop enabled unique item table
|tables = inherent_skills, inherent_skills__inherent_skills_ids
|join = items._pageID=inherent_skills._pageID, inherent_skills._ID=inherent_skills__inherent_skills_ids._rowID
|where = inherent_skills.inherent_skills_text IS NOT NULL
  AND items.class_id NOT IN ("Boots", "Gloves", "Helmet", "Body Armour", "Ring", "Amulet", "Belt", "Shield", "Buckler", "Focus", "Quiver")
|groupBy = items.class_id
|having = items.class_id != "Spear" OR COUNT(inherent_skills__inherent_skills_ids._value) > 1
|orderBy = class_id DESC, required_level ASC, items.name ASC
|level=1
|stat=1
|inherent_skills=1
|large=1
}}

### Other uniques granting skills
{{Drop enabled unique item table
|tables = inherent_skills, inherent_skills__inherent_skills_ids
|join = items._pageID=inherent_skills._pageID, inherent_skills._ID=inherent_skills__inherent_skills_ids._rowID
|where = inherent_skills.inherent_skills_text IS NOT NULL
  AND items.class_id IN ("Boots", "Gloves", "Helmet", "Body Armour", "Ring", "Amulet", "Belt", "Shield", "Buckler", "Focus", "Quiver")
|groupBy = items.class_id
|having = (items.class_id != "Shield" AND items.class_id != "Buckler") OR COUNT(inherent_skills__inherent_skills_ids._value) > 1
|orderBy = class_id DESC, required_level ASC, items.name ASC
|level=1
|stat=1
|inherent_skills=1
|large=1
}}

## List of passives granting skills
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%Grants skill%"
}}

## See also
* Default attack

## Version history
{{Version history table header}}
{{Version history table row|0.5.4|
* Unique Items that grant Skills now use the lowest level of the Skill that you meet the requirements of when equipped, scaling up to the maximum described level on the item as you meet the Skill requirements. As an example, the Lifesprig Unique Wand that grants Level 20 Mana Drain is now able to be equipped at level 1, which will grant level 1 Mana Drain.
** The level/attribute requirements of items are now independent of the level/attribute requirements of the granted skill itself; conversely, the granted skill level no longer affects an item's requirements to equip it. However, level/attribute requirements must be satisfied for a skill to scale up to specific levels. The skill level downscaling is not limited by the item's requirements.{{Undocumented}}
* As a result of the above change, some Uniques have had a level requirement added:
* The Sacred Flame Unique Sceptre now has a level requirement of 55.
* The Eventide Petals Unique Amulet now has a level requirement of 55.
* The Choir of the Storm Unique Amulet now has a level requirement of 55.
}}
{{Version history table row|0.5.0|
* Lesser, Greater and Perfect Jeweller's Orbs can now be used on items with skills on them to increase the number of sockets on the item's granted skills. Using a Jeweller's Orb on Items with multiple skills will affect all skills on that item.
}}
{{Version history table row|0.3.0|
* Items with inherent Skills can now rarely drop with Skill levels up to level 20 in high-tier Maps.
* Fixed a bug where refunding an Ascendancy Passive Skill that granted a Skill would destroy any Support Gems that were socketed into that Skill. These Skills will now stay visible in the Skills menu until all Supports are removed.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
