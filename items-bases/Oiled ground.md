# Oiled ground
source: https://www.poe2wiki.net/wiki/Oiled_ground
last_edit: 2026-06-24T00:14:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Debuffs, Ground effects, Item tables without results

{{status
|name = Oiled Ground
|type = Debuff
|icon = Speed status icon.png
|description = Movement speed Slowed and inflicted with Fire Exposure.
Burning ground or Detonator Skills are guaranteed to Ignite.
}}
{{keyword infobox|OilGround}}

Oiled ground (also referred to as oil ground) is a detrimental ground effect that applies the Covered in Oil debuff, which slows movement speed and applies elemental exposure. Oiled ground can catch on fire by ignited enemies, ignited ground, or Detonator skills, replacing the slow with fire damage over time.

## Related skills
The following skills have effects related to oiled ground:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%oiled ground%" OR skill_gems.gem_description LIKE "%oil ground%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%oiled ground%" OR skill_gems.gem_description LIKE "%oil ground%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%oiled ground%" OR skill_gems.gem_description LIKE "%oil ground%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Ignites inflicted on targets by Oil Ground that has been ignited can no longer compound, and cannot be compounded with by other ignites from the same skill use.
}}
{{Version history table row|0.3.0|
* Oil Ground's duration is now refreshed when it catches fire.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
