# Whirlwind
source: https://www.poe2wiki.net/wiki/Whirlwind
last_edit: 2025-12-17T16:27:48Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Item tables without results

{{keyword infobox|Whirlwind}}

Whirlwinds are objects created by certain spear skills. Certain skills will also interact with them.

## Mechanics
Whirlwinds apply Blind and a 30% movement speed slow to enemies within it.

When the creator moves to the edge of a whirlwind (moving into a whirlwind or moving outside of it), the whirlwind collapses, dealing melee damage and knockback to enemies within it.

Creating a whirlwind where there's already one will add a stage to it instead. Whirlwinds gain increased radius and increased collapse damage and knockback distance per stage. Whirlwind stages are normally capped at 3.

Whirlwinds created over an elemental ground effect (ignited ground, chilled ground, shocked ground) will gain 50% of damage as extra damage of that element. It will also propagate the effects of the ground effect  to enemies inside the whirlwind as well. The whirlwind will lose the elemental effect if it not being affected by the elemental ground for 8 seconds.

## Related gems
### Skill gems
The following skill gems are related to Whirlwinds:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=(items.class_id="Active Skill Gem" OR items.class_id="Meta Skill Gem") AND (items.stat_text LIKE "%Whirlwind%" OR skill_gems.gem_description LIKE "%Whirlwind%")
}}

### Support gems
The following support gems are related to Whirlwinds:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%Whirlwind%" OR skill_gems.gem_description LIKE "%Whirlwind%")
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Whirlwinds now take on elements from overlapping allied Elemental Ground for 8 seconds (previously 4).
}}
{{Version history table row|0.3.0|
* Ground effects captured by Whirlwinds now only last for 4 seconds before the Whirlwind reverts to its normal state.
* Fixed a bug where Ignited Oil Ground wasn't igniting Whirlwinds.
}}
{{Version history table row|0.2.0f|
* Whirlwind Lance and The Whirlwind keyword hover now clarify that the Whirlwind's collapse deals melee damage.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
