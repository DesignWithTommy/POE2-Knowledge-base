# Inevitable Critical Hits
source: https://www.poe2wiki.net/wiki/Inevitable_Critical_Hits
last_edit: 2026-12-08T18:09:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords

{{Keyword infobox|InevitableCriticalHits}}
Inevitable Critical Hits causes a hit to always be a critical hit by rerolling critical hit chance until it succeeds. Each time the crit chance is rerolled, it loses 50% of its critical hit damage.

## Mechanics
* During the critical hit chance calculation, if a hit were to fail its critical hit roll, it will reroll its critical hit chance again until it succeeds. The hit must be able to deal a Critical Hit in order for Forced Outcome to work, meaning it will not work with hits with 0% critical hit chance or if critical hits are disabled in some way.
* The 50% less Critical Damage Bonus penalty per reroll is additive (Ex. The first failed crit has 50% less critical damage bonus, and the second failed crit has 100% less critical bonus and guarantees a crit.)
* Bifurcated Critical Hits and Lucky apply to each critical roll individually before applying the penalty.

## Sources
### Unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%Inevitable&Crit%"
|large=1
|base_item=1
|level=1
|stat=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to Inevitable Critical Hits:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%eventually_crit%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Inevitable Critical Hits granted by the Forced Outcome Notable now have 50% less Critical Damage Bonus per missed Critical Hit (previously 30%).
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
