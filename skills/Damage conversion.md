# Damage conversion
source: https://www.poe2wiki.net/wiki/Damage_conversion
last_edit: 2026-06-18T18:25:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Damage, Pages with broken skill links

{{distinguish|Damage taken as}}
{{for|non-damage conversion|stat conversion}}

{{Keyword infobox|Conversion}}
{{Keyword infobox|Gain}}

Damage conversion is a conversion mechanic that changes a portion of the damage type of a hit into another damage type. The converted damage is only affected by modifiers to their new damage type, and are not scaled through their original damage type. Damage conversions do not apply to damage over time. In general, conversion is a two step process - inherent conversion from skills gems apply first, then conversion from other sources like support gems, items, and the passive skill tree apply to the remainder; however, there are some additional caveats described below.

__TOC__

## Mechanics
Conversion can exist in two forms: 
* Regular conversion: e.g. #% of [Damage Type] Converted to [Damage Type]
* Gain conversion: e.g. Gain #% of [Damage Type] as Extra [Damage Type]

The difference between these forms is the effect they have on the source damage: Regular conversion removes the damage from the source type, while gain conversion leaves it intact. Both occur simultaneously, unless the regular conversion is inherent to a skill.

### Regular conversion
Damage conversion is calculated after combining any sources of additional damage to base damage, but before any damage modifiers (e.g. increased or more damage). See receiving damage for further information on damage order.

Damage can be converted from any damage type to any other damage type, with no restrictions on order. This differs from Path of Exile 1, which had a strict order of damage conversion. 

Converted damage does not retain its original damage type; only the final damage type is used for scaling. For example, if a percentage of physical damage is converted to fire damage, the converted fire damage no longer scales with #% increased Physical damage. This also applies to modifiers to minimum or maximum damage range, such as Heft, Ryslatha's Coil), and Wild Storm. For example, Heft's #% more Maximum Physical Damage does not apply to physical damage converted to fire damage, but it does apply to fire damage converted to physical damage.

Finally, there is also a hidden stat found on certain item base types that convert an item's base stats into another stat. For example, Smithing Hammer converts a percentage of base physical damage to fire damage. This conversion applies before any other local modifiers on the item, including quality or modifiers like Adds # to # Physical Damage or #% increased Physical Damage. The converted fire damage is unaffected by these modifiers.

#### Skill vs other conversion
All sources of conversion apply simultaneously, as a two-step process:

Step 1: Skill-based conversion occurs first. This includes conversion inherent to skills, whether from skill gems, or skills granted by items or (Ascendancy) passive skills. This does not include global conversion effects (e.g. Archmage, Infernal Cry).

Step 2: The resulting damage is then affected by conversion from global or conditional conversion, or conversion from items, buffs, support gems, or passive skills.

Step 1 and Step 2 conversions are not additive.

Example 1:
 If the character uses a skill that converts 80% of Physical damage to Fire, has Avatar of Fire, and deals 100 physical damage, the skill conversion will make it deal 80 fire and 20 physical damage, then Avatar of Fire's 75% fire conversion affects the 20 physical damage, turning that into 15 fire and 5 physical damage. Overall, the player deals 95 fire damage. 

Example 2:
 If the character uses a skill that converts 60% of physical damage to lightning, and is wearing Call of the Brotherhood, and deals 100 physical damage, the skill conversion will make it deal 40 physical and 60 lightning, then Call of the Brotherhood's lightning to cold conversion would apply in the second stage, resulting in 40 physical and 60 cold damage.

#### Overconversion
If conversion in either step exceeds 100% of an original damage type, the conversion is normalized to 100%. For example, if a character converts 100% of physical damage to cold damage and 50% of physical damage to fire damage through item modifiers only, the conversion will be at a ratio of 67%/33% of physical damage as cold/fire instead.

Damage types cannot be converted to the same damage type. This is specifically relevant for overconversion - Painter's Servant is only considered 66% elemental conversion, rather than 99%. For example, cold damage with Painter's Servant and Whisper of the Brotherhood is normalized from 33% fire/0% cold/133% lightning conversion to 20% fire/0% cold/80% lightning.

### "Gain" conversion
Gain conversion adds a value based on the total base value of relevant stats. Like regular conversion, this process occurs before any increased or more modifiers. Gain conversion inherent to skills (e.g. Flame Breath, Lunar Assault) occurs during step 1, and all other sources of gain conversion are then applied during step 2.

Because conversion cannot be recursive, it is possible to gain a percentage of a certain damage type as extra damage of the same damage type. For example, Gain 20% of Damage as extra Fire Damage causes a base damage of 50 phys, 50 fire to become 50 phys, 70 fire.

Example:
 If the character uses {{sl|Explosive Grenade}}, which has 80% of Physical damage to Fire, is wearing Blueflame Bracers, and gains 50% of Damage as extra Fire Damage from consuming Heat, and deals 100 physical damage, the skill conversion will make it deal 80 fire and 20 physical damage, then the extra fire damage would increase it to 130 fire and 20 physical, then Blueflame Bracers wlll convert all the fire damage to cold, resulting in 130 cold and 20 physical damage.

## Skills
### Regular conversion
{{main|List of gems with regular damage conversion}}
{{:List of gems with regular damage conversion }}

### Gain conversion
{{main|List of gems with gain damage conversion}}
{{:List of gems with gain damage conversion}}

## Base items
### Base damage conversion
{{Drop enabled base item table
|where= items.stat_text LIKE "%of this Weapon's base Physical Damage Converted to %Damage (Hidden)%"
|large=1
|class=1
|level=1
|stat=1
}}

### Gain conversion
{{Drop enabled base item table
|where= items.description LIKE "%Gain%Damage%as%"
|orderBy = items.drop_level, items.metadata_id
|large=1
|description=1
}}

## Unique items
### Regular conversion
{{Drop enabled unique item table
|where= items.stat_text LIKE "%damage conver%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Gain conversion
{{Drop enabled unique item table
|where= items.stat_text LIKE "%gain%damage% as %"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passive skills
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%damage%convert%"
OR passive_skills.stat_text LIKE "%damage%gain% as %"
}}

### Ascendancy passives
{{Query ascendancy passive skills
|where=
  passive_skill_stats.id LIKE "%damage%convert%"
OR passive_skills.stat_text LIKE "%as extra%damage%"
}}

### Keystones
{{Query keystone passive skills
|where=
  passive_skills.stat_text LIKE "%damage%convert%"
OR passive_skills.stat_text LIKE "%damage%gain% as %"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Fixed a bug where sources of less minimum or more maximum Physical Attack Damage, such as Heft Support or the Ryslatha's Coil Unique Belt, were not working correctly with damage conversion.
}}
{{Version history table row|0.1.1|rel=before|
* Modifiers that cause you to "Gain #% of Damage as Extra X" now have the appropriate tag of the damage type gained. {{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki=Damage conversion}}
