# Immobilisation
source: https://www.poe2wiki.net/wiki/Immobilisation
last_edit: 2026-06-01T04:08:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Game mechanics, Item tables without results, Pages with broken skill links

{{keyword infobox|Immobilised}}
Immobilisation refers to effects that prevent movement. Heavy stun, pin, freeze and electrocute all cause immobilisation.

## Mechanics
Immobilise effects only refers to the prevention of movement (from one location to another); it does not necessarily refer to preventing any action entirely (e.g. in the case of pin), though they often occur together.

Most immobilise effects have buildup; this causes effects that fail to meet the threshold to apply to accumulate over several applications until buildup reaches 100%, at which point the effect occurs and the buildup resets to 0%.

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%immobilis%"
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%immobilis%" OR items.stat_text LIKE "%immobilis%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to immobilisation:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%immobilis%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to immobilisation:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%immobilis%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
