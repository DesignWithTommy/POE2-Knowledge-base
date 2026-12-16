# Attribute
source: https://www.poe2wiki.net/wiki/Attribute
last_edit: 2026-12-10T16:46:50Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attributes, Pages with broken skill links

{{Keyword infobox|Attributes}}
Strength, dexterity, and intelligence are attributes. Attributes are often requirements of gems and equipment. Characters gain inherent bonuses from attributes.

Attributes can be obtained either through items or through the passive skill tree.

## Mechanics
Strength is required to equip most equipment that grants Armour, as well as various melee-aligned Weapons and Skills. Every 1 Strength grants +2 Life. 

Dexterity, is required to use most equipment that grants Evasion Rating, as well as various range-aligned Weapons and Skills. Every 1 Dexterity grants +6 Accuracy Rating. 

Intelligence is required to use most equipment that grants Energy Shield, as well as various spell-aligned Weapons and Skills. Every 1 Intelligence grants +2 Mana.

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%all%attributes%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%all%attributes%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Passives
There are passive skill nodes are related to attributes

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%attribute%"
  AND passive_skills.stat_text NOT LIKE "%to any%Attribute%"
  AND passive_skills.id NOT LIKE "%Brequel%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Attribute Requirements on all Equipment items have been lowered, particularly at endgame. Endgame Base Types on average have around ~20-25% less Attribute Requirements.
* Attribute Requirements on Skill Gems have been lowered, particularly at endgame. Endgame Skill Gems on average have around ~20-25% less Attribute Requirements.
* Players now gain +6 to Accuracy Rating per Level (previously +3), and each point of Dexterity now grants +6 to Accuracy Rating (previously +5).
}}
{{Version history table row|0.1.0|
* Introduced to the game
}}
{{Version history table end}}
{{sister|poewiki}}
