# Cost
source: https://www.poe2wiki.net/wiki/Cost
last_edit: 2026-12-10T14:45:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Pages with broken skill links, Resources

Cost is a property of active skills. Most skills have a mana cost by default, though costs of life or other resources may also be possible.

The cost of a skill must be paid each time it is used. The cost of skills is spread over a short period of time as the skill is activated. Cancelling a skill mid-activation, such as with a dodge roll, will stop the remaining cost from being spent but will not refund any already spent cost.

Most granted skills and skills which are not cast directly (Ex. triggered skills, page=Blink) do not have a cost. Modifiers which add to skill cost such as {{sl|Archmage}} will not add to their costs.

## Related unique Items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where= item_stats.id LIKE "%cost%"
  AND item_stats.id NOT LIKE "%ritual%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to cost:
### Base cost
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "base_%cost_%" 
  AND passive_skill_stats.id NOT LIKE "%cost_efficiency%" AND passive_skill_stats.id NOT LIKE "%instead%"
}}

### Cost efficiency
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%cost_efficiency%"
}}

### Cost conversion
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%cost_life_instead_of_mana_%"
  OR passive_skill_stats.id LIKE "%costs_converted_to%"
}}

### Miscellany
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%cost%"
  AND passive_skill_stats.id NOT LIKE "base_%cost_%" 
  AND passive_skill_stats.id NOT LIKE "%cost_efficiency%"
  AND passive_skill_stats.id NOT LIKE "%cost_life_instead_of_mana_%"
  AND passive_skill_stats.id NOT LIKE "%costs_converted_to%"
  AND passive_skill_stats.id NOT LIKE "%energy%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%cost%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to cost:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%cost%"
}}

### Keystones
The following Keystones are related to cost:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%cost%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills. The following Skills and Supports are affected by this change: Accelerated Growth, Armour Explosion, Battershout, Blood Explosion, Bone Shrapnel Explosion, Brambleslam, Burning Inscription, Bursting Fen Toads, Caltrops, Catalysing Discharge, Charged Mark Support, Corrupted Cry, Coursing Current, Crash Lightning, Crater, Creeping Chill, Dark Consequences, Deadly Resolve, Decompose, Electromagnetism, Elemental Discharge, Elemental Surge, Embrace The Fall, Empowered Sparks, Fan the Flames, Fiery Death, Fiery Reclamation, Flame Pillar, Fortifying Cry, Fragment Self, Gale Force, Grim Resurrection, Grisly Pyre, Haemocrystals, Hailstorm, Ice Fragments, Iron Ward, Living Lightning, Mana Flare, Meteor, Molten Shower, Plague Bearer, Plague Burst, Poison Spores, Profane Decay, Quill Burst, Righteous Descent, Shattering Spite, Skittering Stone, Soaring Midnight, Starborn Onslaught, Starfall, Static Shocks, Summon Wolf, Tawhoa's Vengeance, Twisted Pact, Valako's Charge, Volcanic Eruption, and Volcanic Steps.
}}
{{Version history table row|0.5.0|
* Skills which have a cost of 0 Mana now display this cost. This allows players to distinguish between skills like default attacks which do not have a cost at all (and are thus unaffected by any + cost modifiers), from those which do have a base cost, but with 0 base value (which are affected by all +cost modifiers, even if they add different resource costs, like adding life cost to a skill with base mana cost 0).
* Crossbow Ammunition Skills now have a base cost of 0 rather than having their cost completely disabled, meaning that effects that add additional costs will now apply to them.
* Many Skills which had no cost now cost 0 Mana, meaning that they can now gain additional costs. This includes default weapon Attacks, item-inherent Skills, and any Triggered Skills from Support Gems and other sources.
}}
{{Version history table row|0.2.0g|
* Most Skills that have no mana cost which you don't cast yourself are now also granted a hidden no skill cost stat preventing them from gaining additional costs, such as from Lich's Eldritch Empowerment Notable Passive Skill. Examples include Elemental Discharge, Impending Doom's Doom Blast and Blink. Spells you cast yourself granted from Wands and Staves will still be able to get additional costs.
}}
{{Version history table row|0.2.0|
* Modifiers adding or subtracting a value to the cost of a Skill now apply before cost multipliers from Supports. Modifiers adding or subtracting a value to the total cost of a Skill are unchanged, these still apply after all other modifiers.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
