# Armour Break
source: https://www.poe2wiki.net/wiki/Armour_Break
last_edit: 2026-12-11T13:29:49Z
categories: Articles with missing files, Debuffs, Pages with broken skill links

{{Keyword infobox|ArmourBreak}}
{{Keyword infobox|ArmourOverbreak}}
Armour Break is a debuff that reduces armour by a specified amount. When the target's armour is reduced to 0 by this effect, they will have Fully Broken Armour, which interacts with certain effects.

## Mechanics
Armour Break lasts for 15 seconds, after which the debuff is removed. If the target's armour value reaches 0 from this, the debuff is replaced with "Fully Broken Armour" which lasts 15 seconds (4 seconds on players). Reapplying Armour Break on a target will refresh the duration of the debuff, but any further Armour Break will not be applied while the target has Fully Broken Armour.

Fully Broken Armour also causes the affected target to take 25% increased physical damage from hits. This does not affect player characters.

The amount of armour broken is tripled against {{c|normal|Normal}} monsters and doubled against {{c|magic|Magic}} monsters.

The Warbringer passive Imploding Impacts allows Armour to be broken below 0. The maximum amount of negative armour a target can have is the inverse of its original armour value; for example, an enemy with 1000 armour can be broken up to -1000 Armour. Negative armour grants a damage multiplier rather than a damage reduction at the same ratio. Mechanics that interact with Fully Broken Armour will function the same way against targets with negative armour.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR items.stat_text LIKE "%broken%armour%" OR items.stat_text LIKE "%armour%broken%"
   OR (skill_gems.gem_description LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR skill_gems.gem_description LIKE "%broken%armour%" OR skill_gems.gem_description LIKE "%armour%broken%"))
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR items.stat_text LIKE "%broken%armour%" OR items.stat_text LIKE "%armour%broken%"
   OR (skill_gems.gem_description LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR skill_gems.gem_description LIKE "%broken%armour%" OR skill_gems.gem_description LIKE "%armour%broken%"))
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR items.stat_text LIKE "%broken%armour%" OR items.stat_text LIKE "%armour%broken%"
   OR (skill_gems.gem_description LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR skill_gems.gem_description LIKE "%broken%armour%" OR skill_gems.gem_description LIKE "%armour%broken%"))
}}

## Related unique items
{{Drop enabled unique item table
|where= (items.stat_text LIKE "%armour%break%" OR items.stat_text LIKE "%break%armour%" OR items.stat_text LIKE "%broken%armour%" OR items.stat_text LIKE "%armour%broken%")
  AND items.stat_text NOT LIKE "%face%broken%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to armour break:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%armour_break%" AND passive_skill_stats.id NOT LIKE "%broken_armour%"
}}

### Fully Broken Armour
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%broken_armour%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to armour break:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%armour_break%" OR passive_skill_stats.id LIKE "%broken_armour%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Armour Break and Fully Broken Armour on Enemies now has a base Duration of 15 seconds (previously 12).
* Fully Broken Armour now grants 25% increased Physical Damage taken (previously 20%).
* Removed sources of Armour Break, Blind, Daze and Impale from the Passive Skill Tree. These debuffs were all trivially obtainable, causing them to feel more like checkboxes than rewarding scaling vectors, and making them harder to inflict allows them to be more powerful and have more interesting interactions for builds that invest in them.
}}
{{Version history table row|0.2.0e|
* Armour break inflicted on players now lasts 4 seconds (previously 12). Armour break inflicted on non-players still lasts 12 seconds.
* Fully broken armour inflicted on players no longer causes the player to take increased physical damage. Fully broken armour on non-players remains unchanged at 20% increased physical damage taken from hits.
}}
{{Version history table row|0.2.0|
* Fully Broken Armour now causes enemies to take 20% increased Physical Damage from Hits.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Hobble
