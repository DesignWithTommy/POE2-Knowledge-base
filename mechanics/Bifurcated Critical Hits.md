# Bifurcated Critical Hits
source: https://www.poe2wiki.net/wiki/Bifurcated_Critical_Hits
last_edit: 2025-12-23T20:06:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords

{{Keyword infobox|ForksCrit}}
Bifuricated Critical Hits will roll twice for critical hit chance, with each roll applying the critical hit damage bonus to the final hit. If both rolls succeed, it will apply the critical hit damage bonus twice.

Luck modifiers to critical hit chance will be applied to each critical hit roll individually.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%Bifurcate%")
}}

## Unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%Bifurcate%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* The "Forks Critical Hits" mechanic is now called Bifuricated Critical Hits.{{undocumented}}
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
