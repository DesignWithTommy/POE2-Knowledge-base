# Fake hit
source: https://www.poe2wiki.net/wiki/Fake_hit
last_edit: 2026-10-15T23:27:12Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: 

Fake hits or "Damage as though" are used in ailment calculations of certain skills and supports.

## Mechanics
* Does not Hit, but X enemies as though Hitting them: This stat describes the base damage for ailment application. Hit damage increases and global damage increases both apply to it. Conversion modifiers apply to these, this includes gain as extra. This extra damage will have no effect unless the damage type can contribute to the ailment. 

* Due to conversion modifiers applying, it is possible to remove the ailment from skills such as Flame Wall by converting it to a damage type that doesnt apply Ignite such as chaos damage through Original Sin. This can be circumvented by modifiers that make chaos damage apply to ignites, such as Blackflame Covenant, Bringer of Flame or Xoph's Pyre.

* Fake hits are able to critically hit and benefits to critical hits apply to it, however on-hit effects such as Energy gain from Cast on Critical, Leech or Culling strike will not apply. This includes other ailments that aren't stated by the Stat.

* Fake hits do not roll for hit chance and cannot miss. They do not benefit from stats which scale off chance to hit such as the critical hit chance from Amazons Critical Strike node. 

* Ignites from Fake hits do not apply their ignite unless Flammability has reached at least 50%, before that has been reached, these skills apply Flammability equal to the Pre-Mitigation fire damage the fake hit would have caused.

## Related Skills
Skills with relevant fake hits
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (items.stat_text LIKE "%as though%" OR skill_gems.gem_description LIKE "%as though%")
  AND items.name NOT IN ('Rolling Magma', 'Bone Cage', 'Frost Bomb')
  OR items.name = "Gas Arrow" OR items.name = "Poisonburst Arrow"
}}

## Related support gems
Support gems that use Fake hits
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%as though%" OR skill_gems.gem_description LIKE "%as though%")
  AND NOT items.name = "Rageforged II" AND NOT items.name = "Retaliate II" AND NOT items.name = "Crystalline Shards" 
  OR items.name = "Creeping Chill"
}}
