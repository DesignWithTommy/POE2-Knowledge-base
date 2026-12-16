# Exposure
source: https://www.poe2wiki.net/wiki/Exposure
last_edit: 2026-12-10T04:55:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Debuffs

{{Keyword infobox|Exposure}}
Exposure is a debuff which reduces resistances against all three elemental damage types.

## Mechanics
Exposure causes afflicted targets to have -20% to elemental resistances, unless otherwise stated. Exposure has less effectiveness on stronger enemies:
* No Changes for {{c|normal|Normal}} Enemies 
* 15% less Exposure effect on {{c|magic|Magic}} Enemies
* 30% less Exposure effect on {{c|rare|Rare}} Enemies
* 50% less Exposure effect on {{c|unique|Unique}} Enemies

This effect can be applied alongside other effects like Elemental Weakness, and can lower an enemy's resistance into the negatives. Exposure duration can be modified by skill effect duration when it is applied by a skill.

## Related skills
The following skills are related to exposure:
{{Skill table
|where=(items.class_id="Active Skill Gem" OR items.class_id="Meta Skill Gem") AND (items.stat_text LIKE "%exposure%" OR skill_gems.gem_description LIKE "%exposure%")
}}

## Related support gems
The following support gems are related to exposure:
{{Skill table
|where=items.class_id="Support Skill Gem" AND (items.stat_text LIKE "%exposure%" OR skill_gems.gem_description LIKE "%exposure%")
}}

## Related augments
The following augments are related to exposure:
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.stat_text LIKE "%exposure%"
|large=1
|responsive=true
|augment_stats=1
}}

## Related unique items
The following unique items are related to exposure:
{{Drop enabled unique item table
|where= items.stat_text LIKE "%exposure%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to exposure:
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%exposure%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to exposure:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%exposure%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Exposure now applies -30% to Elemental Resistances if not otherwise specified (previously -20%).
}}
{{Version history table row|0.3.0|
* Elemental Exposure now has 15% less effect on Magic monsters, 30% less effect on Rare monsters, and 50% less effect on Unique monsters.
* Curse skills and skills that apply Elemental Exposure now can't apply those debuffs to enemies that are significantly higher level than the skill's own level requirement. This requirement is fairly lenient and disappears completely by high gem levels.
}}
{{Version history table row|0.2.0f|
* Fire Exposure and Lightning Exposure Supports have had their wording adjusted to make clear their effects apply to any target, not just Enemies. This is not a functional change, just a clarification of wording.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
