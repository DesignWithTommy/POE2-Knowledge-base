# Iron Reflexes
source: https://www.poe2wiki.net/wiki/Iron_Reflexes
last_edit: 2026-05-28T05:03:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keystone passive skills

Stats: Converts all Evasion Rating to Armour

Iron Reflexes is a keystone passive skill that removes all evasion rating and converts it to armour.

Iron Reflexes essentially converts all sources of flat Evasion Rating to flat Armour, which is then multiplied by your "increased Armour" value as well as any "more Armour" modifiers. "Increased Evasion" and "More Evasion" become effectively useless.

## Mechanics
The final Armour value is calculated with the following formula:
   (Flat AR  + Flat EV) * (1 + [total #% increased/reduced AR]) * (More/Less AR modifiers)

where:

* AR = Armour
* Flat EV = Sum of Evasion Rating from Equipped Items (e.g. Body Armour, Shield) and other sources of additional (flat) Evasion Rating
* Flat AR = Sum of Armour from Equipped Items (e.g. Body Armour, Shield) and other sources of additional (flat) Armour
* More/Less modifiers from different sources are multiplicative with each other.

## Location
Iron Reflexes is located on the bottom side of the passive skill tree.

## Related unique items
These unique items have the Iron Reflexes modifier, which grants the effect of this keystone. This effect does not double up by also having the keystone allocated.

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%Iron Reflexes%" OR items.stat_text LIKE "%Random%Keystone%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0f|
* Fixed a bug where players were gaining 1% of their Evasion Rating as Armour at all times. This also fixes a bug where the Iron Reflexes Keystone Passive Skill and General's Bindings Notable Passive Skill were not providing the correct amount of Armour.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
