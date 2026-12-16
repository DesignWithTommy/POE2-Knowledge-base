# Runic Inscriptions
source: https://www.poe2wiki.net/wiki/Runic_Inscriptions
last_edit: 2026-06-02T20:56:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

{{keyword infobox|RunicInscription}}
Runic Inscriptions are created by certain skills which have interaction with certain effects. All curse skills, as well as a few other skills, create Runic Inscriptions.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Curse" 
  OR items.name="Profane Ritual" OR items.name="Bone Blast")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%runic inscription%")
}}
