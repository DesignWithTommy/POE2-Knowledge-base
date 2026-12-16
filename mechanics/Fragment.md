# Fragment
source: https://www.poe2wiki.net/wiki/Fragment
last_edit: 2026-12-09T16:28:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files

{{For|the mechanic related to crossbow bolt fragments|Merging (gem tag)}}
{{keyword infobox|IceFragment}}

Fragments are objects that are created by various skills; some fragments can be destroyed to deal damage in an area, or interact with other skills. Ice fragments are the most common type of fragments.

## Mechanics
Unless otherwise specified, each fragment can only interact with a single skill use before it is destroyed.

## Related skills
These skills can create or interact with Fragments:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (items.stat_text LIKE "%Fragment%" OR skill_gems.gem_description LIKE "%Fragment%") AND skill_gems.gem_description NOT LIKE "%fragments%can%Merge%"
AND items.name NOT LIKE "Glacial Lance"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.4.0|
* Ice Fragments (created by skills such as from Escape Shot and Ice-Tipped Arrows) are now only able to hit each enemy once per group of Fragments created.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
