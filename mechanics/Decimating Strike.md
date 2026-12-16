# Decimating Strike
source: https://www.poe2wiki.net/wiki/Decimating_Strike
last_edit: 2026-12-12T19:25:46Z
categories: Combat mechanics

{{Keyword infobox|DecimatingStrike}}
Decimating Strike causes enemies to lose a random percentage of their life before damage is applied from an Opening Blow hit.

Damage from Decimating Strike is applied after modifiers that check for full life or Opening Blow conditions.

The percentage of life lost from Decimating Strike is always calculated based on single-player monster life. This results in lower relative life loss when monsters are affected by party stat bonuses.

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%decimating%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
### Ascendancy passive skills
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%decimating%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Certain effects that only trigger against enemies at full life didn't feel great when playing with friends (or friends in the shape of Companions or Minions), so we've added a new mechanic: Opening Blows. A Hit is considered an Opening Blow if the enemy hit is above a certain life threshold (before the damage of the Hit is applied). For Normal Enemies this threshold is at 65% or higher, Magic enemies at 80%, Rare at 90% and Unique at 95%. This new Keyword can be found on items like Marohi Erqi Unique Totemic Greatclub, which now has 'Opening Blows Heavy Stun enemies' (previously 'Heavy Stuns Enemies that are on Full Life'), or on Decimating Strike, which now reads 'Opening Blows remove between 5% and 30% of Life, before the Damage of the Hit is applied'.
}}
{{Version history table end}}
