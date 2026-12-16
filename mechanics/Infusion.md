# Infusion
source: https://www.poe2wiki.net/wiki/Infusion
last_edit: 2026-12-09T17:09:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords, Resources

{{Keyword infobox|ElementalInfusion}}
{{Redirect|Elemental Infusion|the Amazon's granted skill from Infuse Weapon|Elemental Surge}}

Infusions are a stackable buffs which can be consumed by certain spells to gain additional effects. They are generated as remnants that spawn from certain skills.

## Mechanics
The three main Infusions are: Fire Infusion, Cold Infusion, and Lightning Infusion. There is also a fourth type of Infusion called Verisium Infusion, which can act as any one of the other three Infusions.

Elemental Equilibrium adjusts the element type of Elemental Infusions generated.

Elemental Infusions by themselves do nothing, making increased Remnant Effect useless on them.

## Related skills
These skills can generate Elemental Infusions:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%leav%infusion%" OR skill_gems.gem_description LIKE "%create%infusion%")
  AND items.name != "Frost Darts"
  AND items.name != "Frost Wall"
  AND items.name != "Flame Wall"
}}

These skills have effects that consume Elemental Infusions:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_description LIKE "%consume%infusion%"
  AND items.name != "Snap"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%infusion%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%infusion%")
}}

## Related passive skills
The following passive skills are related to infusions:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%infusion%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to infusion:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%infusion%"
}}

### Keystones
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%infusion%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Infusions generated with Living Bomb, Frost Bomb and Orb of Storms are now automatically collected by the caster, no matter how far away they are.
}}
{{Version history table row|0.3.0|
* Added a new mechanic called Elemental Infusion that many Elemental Spells interact with. Some skills create Infusions of a specific element as Remnants on the ground, which can be picked up to grant you the Infusion. Other skills can consume Infusions of a specific type to grant additional bonuses depending on the skill. Some skills consume infusions that match the skill's elemental type, while others have cross-elemental infusions.
* The Lightning/Cold/Fire/Chaos Infusion Support Gems have been renamed to Lightning/Cold/Fire/Chaos Attunement.
* The following have been renamed to avoid confusion with the new Elemental Infusion mechanic:
** Amazon's Infuse Weapon Skill has been renamed to Elemental Surge.
** Spire of Ire's Chaotic Infusion Unique Skill has been renamed to Chaotic Surge.
** The Charge Infusion Skill has been renamed to Charge Regulation.
}}
{{Version history table end}}
