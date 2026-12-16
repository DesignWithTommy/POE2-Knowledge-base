# Impale
source: https://www.poe2wiki.net/wiki/Impale
last_edit: 2026-12-15T21:23:36Z
categories: Articles with missing files, Combat mechanics, Item tables without results, Pages with broken skill links

{{for|the support gem|Impale (support gem)}}
{{Keyword infobox|Impale}}
Impale is a debuff which stores a portion of the physical damage of the hit that applied it. Attacking an impaled target will extract a stack to add physical damage to that hit. Extracting Impale from a poisoned target will create an explosion.

## Mechanics
Each stack of Impale stores 30% of pre-mitigation physical damage of the hit the applied it. Hitting the afflicted target with an attack will extract a stack of Impale, adding the stored damage to that hit as unscalable physical damage.

If the target the Impale was extracted from is also affected by Poison, it will also create a secondary explosion that deals physical damage equal to 20% of the extracted Impale's stored damage to enemies within 1.5 metres. The damage of the explosion is unscalable. The explosion also applies a stack of Festering Wounds, which applies 2% increased effect of Poison on the target per stack. Festering Wounds lasts 8 seconds and can stack up to 20 times.

Impale last 4 seconds on players and indefinitely on non-player targets. Impales can be stacked up to 20 times, and extracting hits will prioritise extracting impales in order of highest to lowest stored damage rather than chronologically.

Hits that inflict impale cannot extract impale.

### Electrified Impale
Electrified Impale has the same effects as regular Impale, except the explosion deals lightning damage equal to 40% of the stored damage. The explosion can also apply Elecrocute.

### Spectral Impale
Spectral Impale has the same effects as regular Impale, except the explosion deals chaos damage equal to 60% of the stored damage.

## Related skills
The following skills are related to Impale:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%impale%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%impale%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%impale%"
}}

## Related unique Items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%impale%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%impale%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Impale is now easier to apply and has new options available on the Passive Skill Tree to further invest in it, but now has a default limit of 20 stacks (previously 60).
* Extracting Impale from a Poisoned target now causes an explosion, dealing unscalable secondary Physical Damage equal to the Impale's stored damage to the target and all other targets within 1.5 metres.
* Hits that can inflict Impale are now always prevented from extracting Impale. The Dreadfist Unique Gloves no longer have the Critical Hits cannot Extract Impale modifier, as that is now an automatic consequence of their Critical Hits inflict Impale modifier.
* Removed sources of Armour Break, Blind, Daze and Impale from the Passive Skill Tree. These debuffs were all trivially obtainable, causing them to feel more like checkboxes than rewarding scaling vectors, and making them harder to inflict allows them to be more powerful and have more interesting interactions for builds that invest in them.
}}
{{Version history table row|0.2.0g|
* Impale inflicted on players now lasts 4 seconds (previously never expired). Impale inflicted on non-players is not affected by this change.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
