# List of shields
source: https://www.poe2wiki.net/wiki/List_of_shields
last_edit: 2026-12-14T03:07:23Z
categories: Item lists, Shields

{{see also|List of unique shields}}

List of base items with the Shield item class.

### Tower Shield (Strength)
{{Query base items
|where=armours.armour_range_average > 0 AND armours.evasion_range_average = 0 AND armours.energy_shield_range_average = 0  AND items.class LIKE "Shield" AND items.rarity_id LIKE "normal"
|large=1
|level=1
|str=1
|ar=1
|stat=1
|block=1
|inherent_skills=1
}}

### Buckler (Dexterity)
{{Query base items
|where=items.class LIKE "%Buckler%" AND items.rarity_id LIKE "normal"
|large=1
|level=1
|dex=1
|ev=1
|stat=1
|inherent_skills=1
}}

### Targe (Strength/Dexterity)
{{Query base items
|where=armours.armour_range_average > 0 AND armours.evasion_range_average > 0 AND armours.energy_shield_range_average = 0  AND items.class LIKE "Shield" AND items.rarity_id LIKE "normal"
|large=1
|level=1
|dex=1
|str=1
|ar=1
|ev=1
|stat=1
|block=1
|inherent_skills=1
}}

### Crest Shield (Strength/Intelligence)
{{Query base items
|where=armours.armour_range_average > 0 AND armours.evasion_range_average = 0 AND armours.energy_shield_range_average > 0  AND items.class LIKE "Shield" AND items.rarity_id LIKE "normal"
|large=1
|level=1
|int=1
|str=1
|ar=1
|es=1
|stat=1
|block=1
|inherent_skills=1
}}

{{Navbox Off-hands}}
{{Navbox Armours}}
{{Navbox Items}}
{{{Sister|poewiki}}
