# The Unseen Path
source: https://www.poe2wiki.net/wiki/The_Unseen_Path
last_edit: 2026-12-10T13:30:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy notable passive skills, Newly released content

{{New content|0.4.0}}
Stats: Walk the Paths Not Taken

The Unseen Path is a notable Ascendancy passive skill for the Oracle that allows the user to allocate special passives on the passive skill tree exclusive to the Oracle.

## Mechanics
{{Keyword infobox|OraclePaths}}
When the player character becomes an Oracle, the passive skill tree will reveal additional passive skills mainly in the Druid section of the passive tree (plus a few clusters in the Sorceress and Marauder sections) that are not obtainable by other classes. These passive skills have blue outlines and connections and a different frame compared to the golden regular passives.

Once The Unseen Path is allocated, the player can allocate passive points into these passives. All Paths Not Taken passives must be unallocated in order to unallocate this ascendancy passive skill.

## List of Paths Not Taken passive skills
### Small passives
{{Passive skill table
|q_where=
  passive_skills.id LIKE "oracle_%"
  AND passive_skills.stat_text > ""
  AND passive_skills.is_notable=0
|large=1
|stat_text=1
}}

### Notable passives
{{Passive skill table
|q_where=
  passive_skills.id LIKE "oracle_%"
  AND passive_skills.is_notable=1
|large=1
|stat_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The First Sting Notable Passive Skill revealed by The Unseen Path now grants 50% chance to Poison against non-Poisoned enemies (previously 30%), and now grants 30% increased Magnitude of Poison you inflict on targets that are not poisoned (previously 80%).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}
