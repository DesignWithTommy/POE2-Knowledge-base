# Distance
source: https://www.poe2wiki.net/wiki/Distance
last_edit: 2026-12-05T17:38:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links

Distance in Path of Exile 2 is measured in metres.

## Nearby{{Anchor|Nearby}}
The term nearby is used in the descriptions of many skill effects, passive skills, and item modifiers. "Nearby" is not a keyword; it merely indicates that an effect applies in a circular area, usually with its radius extending from the character or source of the effect. It is always used in combination with a specified distance in metres. Nearby does not necessarily indicate that the distance can be modified by area of effect modifiers.

## Presence{{Anchor|Presence|In Presence}}
{{Keyword infobox|Presence}}
Modifiers and stats that provide an effect in presence of certain types of entities such as allies or enemies have a base radius of 4 metres.

The Size of this Area can be modified by Presence Area modifiers but not by Skill Area modifiers.

You can view your Presence radius by inspecting the "Presence" tooltip.

You do not have a Presence radius while in stealth.

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%presence%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to presence:
### Presence area of effect
{{Query base passive skills
|where=
  passive_skill_stats.id = "presence_area_+%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to presence:
{{Query ascendancy passive skills
|where=passive_skill_stats.id = "presence_area_+%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Modifiers that applies to Allies in your Presence, such as those on Sceptres and the Grip of Kulemak Unique Ring, no longer stack in a party if multiple party members have Modifiers of the same type. This change does not affect the "Allies in your Presence deal 50% increased Damage" Modifier from the Leer Cast Unique Helmet.
}}
{{Version history table row|0.2.0|
* Presence base radius is now 4 metres (previously 6 metres).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=
}}

{{Sister|poewiki}}
