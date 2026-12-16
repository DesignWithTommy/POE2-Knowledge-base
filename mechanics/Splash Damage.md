# Splash Damage
source: https://www.poe2wiki.net/wiki/Splash_Damage
last_edit: 2026-09-25T19:17:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics

{{Keyword infobox|MeleeSplash}}
Splash Damage is an effect that can be added to strike skills. Strikes with Melee Splash gain an area of effect that hits other enemies in a radius around the target. Melee Splash has a radius of 1.5 metres.

## Related gems
{{Drop enabled gem table
|where= (items.stat_text LIKE "%Splash%")
}}

## Related items
### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%splash%"
|large=1
|stat=1
|level=1
}}

### Unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%splash%"
|large=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
