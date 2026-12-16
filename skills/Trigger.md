# Trigger
source: https://www.poe2wiki.net/wiki/Trigger
last_edit: 2025-12-22T14:51:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Gem tags, Pages with broken skill links

{{Keyword infobox|Trigger}}
Trigger is a skill behavior that causes a skill's effect to occur during certain conditions, instantly without the need of manually casting socketed skills.

Triggers may come from the skill itself, unleashing a secondary skill if its conditions are satisfied, or they can be triggered by the meta skill they are socketed into, if it has enough energy.

## Related skills
A list of skills with the Trigger gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Trigger"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Trigger"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND skill_gems.gem_tags HOLDS "Trigger"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%trigger%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to trigger:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%trigger%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%trigger%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to trigger:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%trigger%"
}}

### Keystones
The following Keystones are related to trigger:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%trigger%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* In addition, we've fixed a bug where numerous supports which support skills "you use yourself" could support skills used by totems or triggered skills. These no longer do so unless they specify otherwise.
}}
{{Version history table row|0.2.0|
* Fixed an issue where some Triggered Skills were able to generate Energy, such as Burning Inscription.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
