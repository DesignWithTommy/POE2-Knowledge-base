# Corrupted Blood
source: https://www.poe2wiki.net/wiki/Corrupted_Blood
last_edit: 2026-12-09T21:01:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results, Pages with broken skill links

{{status
| name                   = Corrupted Blood
| type                   = Debuff
| icon = Corrupted Blood status icon.png
| description = 
}}
{{Keyword infobox|CorruptedBlood}}
Corrupted Blood is a debuff. Whenever the afflicted target loses life, and equal amount of Corrupted Blood is deducted, doubling the total life loss.

It should not be confused with bleeding.

__TOC__

## Mechanics
When Corrupted Blood is applied to a target, it gets stored on that target. By itself, Corrupted Blood does nothing. When the afflicted takes damage to their life, an equal of Corrupted Blood will be removed from that target, doubling its damage. Damage exceeding the amount of Corrupted Blood on the target does not get amplified.

The extra damage from Corrupted Blood is dealt as life loss and it does not itself count as damage.

Corrupted Blood is capped at 50% of the target's maximum life.

Corrupted Blood does not expire. Recovering life beyond your maximum will remove Corrupted Blood equal to the recovered amount.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem")
  AND (items.stat_text LIKE "%corrupted blood%" OR skill_gems.gem_description LIKE "%corrupted blood%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Meta Skill Gem")
  AND (items.stat_text LIKE "%corrupted blood%" OR skill_gems.gem_description LIKE "%corrupted blood%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%corrupted blood%" OR skill_gems.gem_description LIKE "%corrupted blood%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%corrupted blood%" 
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to corrupted blood:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%corrupted_blood%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Corrupted Blood mechanic has been reworked. It now is a debuff that causes additional Life Loss when taking damage. By default, a player or monster can only have Corrupted Blood inflicted on them up to half their maximum Life. Losing Life due to taking damage removes an equal amount of Corrupted Blood to double the amount of Life lost. If the damage causes more Life Loss than the amount of Corrupted Blood that can be removed, the excess is not doubled. Excess Life Recovery will harmlessly remove Corrupted Blood. Hits that inflict Corrupted Blood cannot also remove Corrupted Blood.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
