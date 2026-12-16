# Book of Specialisation
source: https://www.poe2wiki.net/wiki/Book_of_Specialisation
last_edit: 2026-12-13T23:07:50Z
categories: Disambiguation pages, Quest items

Books of Specialisation are quest items that grants two Weapon Set Passive Skill points when used.

## List of quest rewards that grant Weapon Set Passive Skill points
A total of 24 Weapon Set Passive Skill points can be acquired for each character. While most of them come from using a Book of Specialisation, some of them come from different items or rewards.

{{Item table
|where = items.class_id = "QuestItem"
  and items.is_in_game = true
  AND (items.name = "Book of Specialisation"
  OR items.description LIKE "%Weapon Set Passive%"
  OR items.help_text LIKE "%Weapon Set Passive%")
  AND items.name != "Olroth's Boon"
|orderBy = items.metadata_id, items.name
|description=1
|help_text=1
|drop_text=1
}}

{{Disambiguation}}
