# Idol
source: https://www.poe2wiki.net/wiki/Idol
last_edit: 2026-09-15T17:06:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Idols

Idols are a type of augment that can be socketed into equipment.

__TOC__

## Acquisition
* Regular Idols have a chance to drop from any monster possessed by an Azmerian Wisp. Endgame Idols can only drop from Azmerian Wisp-possessed monsters in level 65+ areas. 
* Ritual idols can only be obtained as a Favour reward from The Queen's Ritual, which can only appear after {{psl|Mysterious Rites}} is allocated.
* Ancient Augment idols can drop from the The Bodach.

## Mechanics
Fox Idol, Rabbit Idol, and Stag Idol, as well as all endgame idols, have a limit of 1 per character. (If your character has multiple items with the same Idol equipped, the items with those Idols will be disabled until the duplicate Idol is replaced.)

Additionally, Ancient Augment Idols (along with certain other Runes, Soul Cores, and Abyssal Eyes) are limited to one Ancient Augment per character.

The Shaman ascendancy passive Wisdom of the Maji causes the user to gain an additional Bonded enchantment from Idols. Fox Idol adds an enchantment that grants the Bonded modifier of Idols socketed to the body armour.

## List of idols
### List of regular idols
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Idol"
  AND items.required_level = 50
  AND items.name NOT LIKE "Carved%"
  AND items.tags HOLDS NOT LIKE "%corrupted_idol%"
|large=1
|drop_level=1
|augment_limit=1
|augment_stats=1
|drop_text=1
}}

### List of Ritual idols
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Idol"
  AND items.tags HOLDS LIKE "%corrupted_idol%"
|large=1
|drop_level=1
|augment_limit=1
|augment_stats=1
|drop_text=1
}}

### List of Ancient Augment idols
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Idol"
  AND items.name LIKE "Carved%"
|large=1
|drop_level=1
|augment_limit=1
|augment_stats=1
|drop_text=1
}}

## Related Unique items
{{Drop enabled unique item table
|where=items.stat_text LIKE "%Idol%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
### Ascendancy passive skills
The following Ascendancy passive skills are related to idols:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%idol%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Existing Augment Talismans have been renamed to Idols.
}}
{{Version history table row|0.2.1|
* Added 7 new Endgame Talismans.
}}
{{Version history table row|0.2.0f|
* Sceptres can now have sockets, and we've added a new set of Talisman modifiers for Sceptres to allow upgrades to your Minions at mid to late game.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
