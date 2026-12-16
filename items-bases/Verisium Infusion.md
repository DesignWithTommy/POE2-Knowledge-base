# Verisium Infusion
source: https://www.poe2wiki.net/wiki/Verisium_Infusion
last_edit: 2026-07-01T23:02:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item tables without results, Keywords, Resources

{{Keyword infobox|VerisiumInfusion}}

Verisium Infusions are a type of infusion that acts as a wild card for any of the other three elemental infusions. They are granted by certain Kalguuran skills.

## Mechanics
Verisium Infusions can be used in place of a Fire, Cold, or Lightning Infusion for skills. Like elemental infusions, they last 20 seconds. The maximum number of Verisium Infusions you can have is equal to the highest maximum among your elemental infusions.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%verisium infusion%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_description LIKE "%verisium infusion%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_description LIKE "%verisium infusion%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.1|
* The maximum number of Verisium Infusions that you can have at once is now equal to the maximum number of any single type of Elemental Infusion you can have.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}
