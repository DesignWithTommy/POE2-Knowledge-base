# Energy Shield
source: https://www.poe2wiki.net/wiki/Energy_Shield
last_edit: 2026-01-16T20:53:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Articles with unconfirmed statements, Defences, Pages with broken skill links, Resources

{{redirect|Energy Shield|the small passive skill|Energy Shield (passive skill)}}

{{Keyword infobox|EnergyShield}}

Energy Shield (abbreviated as ES) is one of the three core defences that can be found on equipment. It is associated with intelligence and acts as an additional hit points on top of life that recharges over time if the defender does not lose energy shield or life for a short duration. Bleeding and poison damage bypasses energy shield to damage life directly, while chaos damage deals twice as much damage against energy shield.

__TOC__

## Mechanics
### Damage mitigation
Energy shield protects life by being depleted first before taking damage to life. 
The damage inflicted on Energy Shield is calculated after all damage mitigation factors, such as physical or elemental resistances, have been taken into account.

Damage from Bleeding and Poison bypass energy shield, damaging life directly. Certain items may also cause damage to bypass energy shield.

Chaos damage removes twice as much energy shield as other damage types. This does not affect the overall damage dealt{{confirm}}. In the case that Chaos Damage deals damage to both Energy Shield and Life (or Mana) in a single instance of damage, it will not affect the Life or Mana removed.

### Recharge
{{Keyword infobox|ESRecharge}}
If energy shield is not at full and life or energy shield have not been lost for a short delay (also known as "start of Energy Shield Recharge"), it will begin to recharge 12.5% of maximum energy shield per second. Energy shield recharge is considered a form of recovery, but it is not regeneration. Any damage taken to Life or ES will interrupt recharge, restarting the delay timer.

Other forms of recovery do not interact with recharge.

{{psl|q_where=passive_skills.id="passive_keystone_eternal_youth"}} and Tetzlapokal's Desire allows life to recharge. Life recharges at a rate of 12.5% of maximum life with a 4 second recharge delay, same as ES recharge. Modifiers to ES recharge rate and delay will also affect life recharge.

#### Start of Energy shield Recharge
{{Keyword infobox|FasterESRechargeStart}}

Energy shield will start recharging if the character does not take any damage for a certain period of time. By default, this time is 4 seconds. It can be reduced with #% faster start of Energy Shield Recharge modifiers from passive skills and equipment. 

Let r be the sum of  #% faster start of Energy Shield Recharge modifiers (as a percentage). The delay period in seconds is given by:

{{math|formula=
\text{Delay Period} = {400 \over 100 + r}
}}

For example, having 100% faster start of Energy Shield Recharge results in a delay period of 400/200 = 2 seconds.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%energy shield%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%energy shield%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%energy shield%"
}}

## Unique items
{{See also | List of unique armours granting energy shield}}

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=(item_stats.id LIKE "%energy_shield_+\%%" OR item_stats.id LIKE "%global_defences_+\%%") AND item_stats.id NOT LIKE "%local%"
|level=1
|stat=1
|stat_column1_header=+% ES
|stat_column1_stat_format=add
|stat_column1_stat1_id=maximum_energy_shield_+%
|stat_column1_stat2_id=global_defences_+%
}}

### +# to maximum Energy Shield
Unique items that grant a flat bonus to the global energy shield rating.
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=(item_stats.id LIKE "%base_maximum_energy_shield%" OR item_stats.id LIKE "%local_left_ring_slot_energy_shield%") AND item_stats.id NOT LIKE "%local%"
|level=1
|stat=1
|stat_column1_header=+ ES
|stat_column1_stat_format=add
|stat_column1_stat1_id=base_maximum_energy_shield
}}

### #% increased Energy Shield Recharge Rate
Unique items that grant #% increased Energy Shield Recharge Rate.
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=item_stats.id LIKE "%energy_shield_recharge_rate_%+\%%" AND item_stats.id NOT LIKE "%local%"
|level=1
|stat=1
|stat_column1_header=+% RR
|stat_column2_header=x% RR
|stat_column1_stat_format=add
|stat_column2_stat_format=add
|stat_column1_stat1_id=energy_shield_recharge_rate_+%
}}

### #% faster start of Energy Shield Recharge
Unique items that grant faster start of Energy Shield Recharge.
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=item_stats.id LIKE "%energy_shield_delay%" AND item_stats.id NOT LIKE "%local%"
|level=1
|stat=1
|stat_column1_header=+% faster start
|stat_column1_stat_format=add
|stat_column1_stat1_id=energy_shield_delay_-%
}}

### Miscellaneous stats
Unique items that grant other modifiers related to energy shield.

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=item_stats.id LIKE "%energy_shield%"  
AND item_stats.id NOT LIKE "local_energy_shield%" 
AND item_stats.id NOT LIKE "local%energy_shield%+%" 
AND item_stats.id NOT LIKE "maximum_energy_shield_+%" 
AND item_stats.id NOT LIKE "global_defences_+%" 
AND item_stats.id NOT LIKE "base_maximum_energy_shield" 
AND item_stats.id NOT LIKE "energy_shield_delay_-%" 
|level=1
|stat=1
|large=1
}}

## Modifiers
### Energy shield armours
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 1
  AND mod_spawn_weights.tag = "int_armour"
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Hybrid armour/energy shield armours
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 1
  AND mod_spawn_weights.tag = "str_int_armour"
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Hybrid evasion/energy shield armours
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 1
  AND mod_spawn_weights.tag = "dex_int_armour"
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Belts, Rings & Amulets
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 1
  AND mod_spawn_weights.tag IN ("belt", "ring", "amulet")
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Jewels
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 10
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

### Crafted
{{Query spawnable modifiers
|where=
  mod_stats.id LIKE "%energy_shield%"
  AND mods.domain = 9
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}- Missing "Faster Start of Energy Shield Recharge" craft on rings (query doesn't fetch this mod for some reason)

## Passive skills
There are passive skills that grant energy shield bonuses.

### Base energy shield
These passive skills grant additional base maximum energy shield.
{{Query base passive skills
|where=passive_skill_stats.id = "base_maximum_energy_shield"
}}

### Maximum energy shield
These passive skills grant increases or reductions to maximum energy shield.
{{Query base passive skills
|where=passive_skill_stats.id = "maximum_energy_shield_+%"
  OR passive_skill_stats.id LIKE "%energy_shield_+\%%"
}}

### Energy shield recharge rate
These passive skills grant increased rate of energy shield recharge.
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%energy_shield_recharge_rate_+\%%"
}}

### Energy shield recharge delay
These passive skill grants faster or slower start of energy shield recharge.
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%energy_shield_delay_-\%%"
}}

### Stun/ailment threshold
These passive skill grants stun or ailment threshold based on maximum energy shield.
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%threshold%maximum_energy_shield%" OR passive_skill_stats.id LIKE "%maximum_energy_shield%threshold%"
}}

### Miscellany
These passive skills are related to energy shield, but do not fit into any other category.
{{Query base passive skills
|where=
    passive_skill_stats.id LIKE "%energy_shield%"
    AND passive_skill_stats.id NOT IN ("base_maximum_energy_shield")
    AND passive_skill_stats.id NOT LIKE "%energy_shield_+\%%"
    AND passive_skill_stats.id NOT LIKE "%energy_shield_recharge_rate_+\%%"
    AND passive_skill_stats.id NOT LIKE "%energy_shield_delay_-\%%"
    AND passive_skill_stats.id NOT LIKE "%threshold%maximum_energy_shield%"
    AND passive_skill_stats.id NOT LIKE "%maximum_energy_shield%threshold%"
}}

### Keystones
{{Query keystone passive skills
|where=
    passive_skills.stat_text LIKE "%Energy Shield%"
}}

### Ascendancy skills
The following Ascendancy class skills are related to energy shield:
{{Query ascendancy passive skills
|where=
  passive_skills.stat_text LIKE "%Energy Shield%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* The character sheet now displays how much item armour, evasion and/or energy shield you have.
}}
{{Version history table row|0.4.0c|
* (Hotfix 5) Energy Shield and Life Recharge is now delayed on logging in.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{sister|poewiki}}
