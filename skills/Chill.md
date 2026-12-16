# Chill
source: https://www.poe2wiki.net/wiki/Chill
last_edit: 2026-10-28T04:26:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ailments, Articles with unconfirmed statements, Pages with broken skill links

{{status
| name                   = Chilled
| type                   = Ailment
| icon                   = Chill status icon.png
| description            ={{c|normal|}}
}}
{{Keyword infobox|Chill}}
Chill is a debuff and elemental ailment aligned with cold damage. Chill inflicts an action speed slow.

## Mechanics
All cold damage above a minimum ailment threshold applies chill. Chill must be able to inflict a 30% or higher magnitude slow, otherwise it is discarded. The magnitude of the Chill scales the slow effect and depends on the damage taken by the enemy after mitigation relative to the enemy's ailment threshold, up to a maximum of 50%. This value can go up to 70% with Stormweaver's {{psl|Heavy Snows}}.

Chill is a Slow thus its magnitude is affected by modifiers to Slow Magnitude. The 'less slow effect' modifier from enemy rarity applies after the maximum chill effect is applied - for instance unique monsters, which have 50% less effect of slow on them, effectively have a maximum chill magnitude of 25%.{{confirm|reason=Does this reduce the effect of stats that scale from chill effect, such as Heatshiver?}}

Chills independent of damage (e.g. Chilled Ground) inflict a default slow of 30% unless otherwise specified.

Unless otherwise specified, Chill has a base duration of 2 seconds on characters, and 8 seconds on non-characters. Skill effect duration does not affect the duration of chill.

Chill is independent from Freeze.

### Reverse chill
The effect of chill can be reversed with Sierran Inheritance, causing chills on you to apply a more action speed modifier instead. This is a separate multiplier from skill speed and affects all animations including movement, skills, opening portals, recovering from heavy stuns, etc.

Players can be more reliably chilled either by taking damage (e.g. from enemies or self-damage from Fireflower or Scold's Bridle) or by reflecting chill (e.g. Shackles of the Wretched with the legacy Vaal cultivation modifier {{ml|UniqueMutatedVaalReflectElementalAilmentsToSelf}} or by attacking a monster with the Vision Rune runic modifier).

Both methods are scaled by #% increased/reduced Slowing Potency of Debuffs on You, but only reflected chills are scaled by Debuffs you inflict have #% increased/reduced Slow Magnitude.

Most of the character's modifiers and stats that directly modify your chills apply when reversed if reflected. This does not occur if you are chilled by damage from enemies.
* {{psl|Heavy Snows}} allows reflecting two stacks of chill on yourself, up to 70% magnitude - equal to 70% more action speed with two maximum magnitude chills.
* Snakebite with {{psl|Way of the Stonefist}} allows reflecting two stacks of chill on yourself without a maximum magnitude penalty.
* Asphyxia's Wrath's {{ml|UniqueEnemiesChilledIncreasedDamageTaken1}} causes you to take reduced damage equal to chill magnitude, up to 85% reduced damage taken.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%chill%" OR skill_gems.gem_description LIKE "%chill%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%chill%" OR skill_gems.gem_description LIKE "%chill%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%chill%" OR skill_gems.gem_description LIKE "%chill%")
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%chill%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%chill%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to chill:
### Chill magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id = "chill_effect_+%"
}}

### Chill duration
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%chill_%duration_+%"
}}

### Chill effect on you
{{Query base passive skills
|where=
  passive_skill_stats.id = "chill_effectiveness_on_self_+%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%chill%"
  AND passive_skill_stats.id NOT IN ("chill_effect_+%", "chill_effectiveness_on_self_+%")
  AND passive_skill_stats.id NOT LIKE "%chill_%duration_+%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to chill:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%chill%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Chill now lasts 8 seconds on non-players by default (previously 2 seconds). It still lasts 2 seconds on players. Chills on any target are now discarded if their magnitude is less than 30% (previously 5%).
* Unspecified chill now has a base value of 30% (from 20%).{{Undocumented}}{{confirm}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
