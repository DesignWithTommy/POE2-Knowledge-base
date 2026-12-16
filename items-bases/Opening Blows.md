# Opening Blows
source: https://www.poe2wiki.net/wiki/Opening_Blows
last_edit: 2026-12-15T05:25:15Z
categories: Combat mechanics, Item tables without results

Opening Blows is a game mechanic. A hit is an Opening Blow if the target is above a certain life threshold before that hit was applied, which is based on the target's rarity. It can be viewed as a more lenient version of "On Full Life" effects.

Opening Blows uses the following life thresholds:
* {{c|normal|Normal}} enemy: 65%
* {{c|magic|Magic}} enemy: 80%
* {{c|rare|Rare}} enemy: 90%
* {{c|unique|Unique}} enemy: 95%

## Related mechanics
* Decimating Strike
* Culling Strike

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%opening%blow%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%opening%blow%"
|large=1
|level=1
|stat=1
|inherent_skills=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%opening%blow%"
}}

### Ascendancy passive skills
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%opening%blow%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Certain effects that only trigger against enemies at full life didn't feel great when playing with friends (or friends in the shape of Companions or Minions), so we've added a new mechanic: Opening Blows. A Hit is considered an Opening Blow if the enemy hit is above a certain life threshold (before the damage of the Hit is applied). For Normal Enemies this threshold is at 65% or higher, Magic enemies at 80%, Rare at 90% and Unique at 95%. This new Keyword can be found on items like Marohi Erqi Unique Totemic Greatclub, which now has 'Opening Blows Heavy Stun enemies' (previously 'Heavy Stuns Enemies that are on Full Life'), or on Decimating Strike, which now reads 'Opening Blows remove between 5% and 30% of Life, before the Damage of the Hit is applied'.
}}
{{Version history table end}}
