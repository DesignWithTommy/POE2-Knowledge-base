# Ground surface
source: https://www.poe2wiki.net/wiki/Ground_surface
last_edit: 2026-10-07T21:24:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Ground effects, Item tables without results

{{keyword infobox|ElementalGround}}
A ground surface or ground effect is an area of effect on walkable terrain that applies a beneficial effect to you and allies, or a detrimental effect to enemies, that are standing on it. 

An Elemental ground surface is a ground effect corresponding to an Elemental ailment, specifically referring to Ignited ground, Chilled ground, and Shocked ground.

__TOC__

## Mechanics
Detrimental ground effects do not affect the ground effect's creator or their allies. Beneficial ground effects do not affect your enemies, unless they also grant a detrimental effect.

Most ground effects passively existing from environmental effects are usually considered enemy ground effects, though in certain cases they may affect enemies as well.

Note that certain player or minion skills can interact with enemy ground effects; for example, Eye of Winter can benefit from an enemy's ground effect.

Ground effect area modifiers have a hidden base radius value; stats that affect monster area of effect will also scale this radius.

## List of ground effects
{| class="wikitable sortable"
|+ List of ground effects
|-
! Ground effect !! Type !! Effects
|-
| Ignited ground || Detrimental, Elemental || Enemies accumulate Flammability and become ignited
|-
| Chilled ground || Detrimental, Elemental || Enemies are chilled
|-
| Shocked ground || Detrimental, Elemental || Enemies are shocked
|-
| Poison Cloud || Detrimental || Applies poison. Can be destroyed with detonator skills or ignite to deal fire damage.
|-
| Jagged ground || Detrimental || Reduces movement speed
|-
| Oiled ground || Detrimental || Applies {{stl|Covered in Oil}}. Can be destroyed with detonator skills or ignite to replace the slow with fire damage over time.
|-
| Consecrated ground || Beneficial || Grants life regeneration and reduced effect of curses on you
|-
| Soaring ground || Beneficial || Grants increased evasion, increased damage while on full life, and Onslaught
|-
| Withering ground || Detrimental || Inflicts {{stl|Withered}} every second
|-
| Caustic ground || Detrimental || Inflicts chaos damage over time
|-
| Desecrated ground || Detrimental || Inflicts physical damage over time and prevents recovery of life and energy shield
|}

## Related skills
The following skills have effects related to ground surfaces:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ground surface%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%ground surface%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%ground surface%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%ground%surface%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Skills with Expanding ground effects were unintentionally scaling radius over time instead of area of effect. They still scale the radius, though we have updated the descriptions and lowered the values on many of the affected skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
