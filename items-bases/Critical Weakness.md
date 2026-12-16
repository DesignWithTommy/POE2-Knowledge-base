# Critical Weakness
source: https://www.poe2wiki.net/wiki/Critical_Weakness
last_edit: 2026-12-09T22:16:15Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Item tables without results

{{status
| name                   = Critical Weakness
| type                   = Debuff
| description            = Critical Weakness causes hits against affected targets to have +1% to Total Critical Hit Chance, and can stack up to 10 times. If not otherwise specified,  each stack lasts for 8 seconds.
}}

Critical Weakness is a stackable debuff that causes hits against an affected target to gain +1% to Total Critical Hit chance, up to a maximum of +10% at 10 stacks.

## Mechanics
The critical hit chance granted by Critical Weakness applies to total critical hit chance, after any increases/reductions or other multipliers.

The duration of each stack is independent of each other and does not refresh when a new stack is gained. Newer stacks will replace the oldest stacks.

## Related gems
The following gems are related to Critical Weakness:
### Active skills
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND items.stat_text LIKE "%Critical Weakness%"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

### Support gems
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%Critical Weakness%"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

## Related base items
{{Drop enabled base item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where= items.class_id NOT IN ("Active Skill Gem", "Support Skill Gem", "Meta Skill Gem") AND
  (items.stat_text LIKE "%Critical Weakness%" OR items.stat_text LIKE "%Malice%")
|large=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%Critical Weakness%" OR items.stat_text LIKE "%Malice%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to critical weakness:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%critical_weakness%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to critical_weakness:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%critical_weakness%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Critical Weakness Debuff now grants +1% to Total Critical Hit Chance (previously Base Critical Hit Chance), meaning that it no longer scales with percentage modifiers to the Hit's Critical Hit Chance.
* It now lasts 8 seconds by default (previously 4), and now has a maximum of 10 stacks (previously 20).
}}
{{Version history table row|0.2.0|
* Critical Weakness stacks now track duration individually, rather than refreshing the duration of all stacks when a new stack is gained.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}
