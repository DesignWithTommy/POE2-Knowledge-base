# Quality
source: https://www.poe2wiki.net/wiki/Quality
last_edit: 2026-12-09T18:55:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Item mechanics, Pages with broken item links, Pages with broken skill links

{{Keyword infobox|Quality}}
Quality is a stat that improves the signature stats of an Equipment or adds additional bonuses to Skill Gems. Each item type has a Currency Item associated with it that increases its Quality.

## Mechanics
Quality can be applied to most Equipment (Quivers, Jewels, and Belts are the exceptions), Flasks, Charms, and Skill Gems. Any item with at least 1% quality will state "{{c|normal|Superior}}" in front of the base type when dropped on the ground but not when in your inventory.

Quality is a unique multiplier, applying its effect to the related stat after all other modifiers, including Corruption/Sanctification magnitude modifiers. Once Quality is applied, the values are then truncated.

### Amount
All Items that can have Quality applied to it have a default limit of 20% Quality. Certain effects allow Quality to be increased beyond this limit. Items have a hard limit 50% quality, but global modifiers to quality are not subject to this cap. Quality cannot go below 0%.

When applying Quality to an item using Currency, the Equipment's Item Level will determine how much Quality you get. The higher the Item Level, the less Quality each Currency Item will apply. 

Gemcutter's Prism always add 5% Quality to Skill Gems. 

### Obtaining items with over 20% quality
* {{c|normal|Normal}} items of at least item level 78 can rarely drop as an Exceptional base with Quality over 20% (up to 30%). These items will have the "{{c|normal|Exceptional}}" prefix in front of the base type until it is upgraded/identified. 
* Corrupting a Flask, Charm, or Skill Gem may cause it to gain or lose up to 10% Quality, and can exceed the 20% limit, up to 23%.
* Breach Ring have an implicit modifier that sets its maximum quality to 40%. The Genesis Tree can add a chance for Breach Rings to instead be a Refined Breach Ring, which has a maximum quality of 45%.
* Infusers can raise an item's quality over 20%, granting up to +10% additional quality total, which can stack with other sources of maximum quality. This process has a chance to corrupt the item, but won't modify it unpredictably. This added quality is the same bonus as additional quality on Exceptional items.
* Essence of the Breach adds a crafted modifier to jewellery that grants +20% to maximum quality. Removing this modifier will not change the current quality on the item.
* Serle's Grit has maximum quality of 40%.
** Legacy of Serle's Grit adds an enchantment that set a one-handed maces maximum quality to 40%.

### Skill gems
All Skill Gems have varying Quality effects, providing bonuses to that skill. Skill Gems cannot drop with Quality, due to the fact that Uncut Gems do not have Quality. Support Gems cannot have Quality added to them. 

Effects which grant a global increase to Gem Quality apply independently of the default 20% limit. Quality above 20% continue to add to these bonuses.

The Gemling Legionnaire skill Advanced Thaumaturgy adds an additional quality effect to all skill gems.

### Ascendancy skills
Skills granted by Ascendancy class passives cannot have Quality added to them using Currency. The only way to add Quality to these skills is with modifiers that grant a Global Quality increase to skills (e.g. name=Loreweave), support gems that add quality to the socketed skill (e.g. Dialla's Desire), and anointing certain passive nodes (e.g. Paragon).

### Skills granted through items
Adding Quality to items that grant an Inherent Skill as an implicit modifier, also adds Quality to the attached Skill.
* Inherent Skills from Amulets do not inherit the Quality of the Amulet.

### Equipment
* Martial Weapons gain more base Physical Damage with Quality. Any Non-Physical Damage on the weapon, whether as Added Damage or as a hidden damage conversion modifier, does not get increased.

* Wands, Staves, and Sceptres do not gain any stats from Quality. Their Inherent Skills receive the Quality instead.

* Armour (equipment) gain more base Defence with Quality.

### Charms
Charm Quality increases the Local Duration of the Charm, making the effect last for longer. Charms can naturally drop with Quality, although there is no way to manually add Quality to it at the moment. However their Quality can be modified through Corruption, potentially adding/removing Quality.

### Amulets and rings
Catalysts are used to add Quality to Amulets and Rings, up to a maximum of 20%. These currency items vary in effects, and using a different type overrides the previous Quality effect.

## Quality effects
{| class="wikitable"
|-
! Item type !! Currency !! Effect per % quality
|-
| Martial weapons || Blacksmith's Whetstone || 1% more local Physical Damage
|-
| Wands, Sceptres, and Staves || Arcanist's Etcher || +1% to inherent skill quality{{efn|name=Skill quality}}
|-
| Armour (equipment) || Armourer's Scrap || 1% more local Armour/Evasion/Energy Shield/Runic Ward
|-
| Amulets and Rings || Catalyst || 1% increased modifier magnitude
Modifier tag varies by catalyst
|-
| Flasks || Glassblower's Bauble || 1% more local Life/Mana Recovery
|-
| Charms ||  || 1% increased local Duration
|-
| Skill gems || Gemcutter's Prism || Varies by skill
|}

## Related items
### Currencies
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
  AND (items.description LIKE "%quality%" OR items.stat_text LIKE "%quality%")
|large=1
|stat=1
|description=1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%quality%"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
|large=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%quality%"
|stat=1
|level=1
|large=1
}}

## Augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%quality%" OR augments.stat_text_bonded LIKE "%quality%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related support gems
{{Drop enabled gem table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%quality%")
|gem_tier=false
|large=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%quality%"
  AND passive_skills.is_atlas_passive != true
  AND passive_skill_stats.id NOT LIKE "%Brequel%"
}}

### Ascendancy passive skills
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%quality%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The hard cap on item quality is now 50% (previously 40%). Note for worried Gemlings: this cap only applies to quality on the item itself, not quality granted to the item by another source.
}}
{{Version history table row|0.3.0|
* Items found in very high level areas that can have random quality can now have up to 30% quality. Quality currency still cannot apply more than 20% Quality to an item.
}}
{{Version history table row|0.2.0g|
* Sceptres, Wands, and Staves can now correctly roll an additional Rune Socket as a Corruption outcome.
** This replaced the outcome that grants ±10% to caster weapon Quality, up to 23%, which also affected the quality of granted skills.{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Fixed a bug where Quality on Sceptres multiplied the amount of Spirit they granted instead of granting Quality to their inherent Skill.
}}
{{Version history table row|0.1.1|
*Flasks with Quality are now able to be salvaged.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Notes
{{Notelist|notes=
{{efn|name=Skill quality|As of version 0.2.0, inherent skills found on wands, sceptres, and staves now gain an equivalent amount of quality as the weapon itself. This is correctly reflected in the Skills Panel, but is currently not reflected in the gem's hover tooltip.{{bug}} Global quality effects apply to Wand/Sceptres/Staves and are reflected in both gem's hover tooltip as well as Skills Panel.}}
}}

{{sister|poewiki}}
