# Path of Exile 2: The Last of the Druids
source: https://www.poe2wiki.net/wiki/Path_of_Exile_2%3A_The_Last_of_the_Druids
last_edit: 2026-09-23T23:51:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Expansions

{{Event
| name                   = The Last of the Druids
| type                   = expansion
| release_version        = 0.4.0
| release_date           = 2025-12-12T19:00:00Z
| links                  = [https://pathofexile2.com/druids Expansion page]
}}

Path of Exile 2: The Last of the Druids is the third Early Access expansion for Path of Exile 2. It was officially announced by Grinding Gear Games on November 20, 2025 and releases on December 12, 2025 with version 0.4.0 alongside Fate of the Vaal league. 

The expansion adds the Druid character class, talismans, new Primal skills including shapeshifting, and new Ascendancy classes.

{{TOC right}}

## Features
* New playable class: Druid
* New weapon class: Talismans
* New Ascendancy classes: Shaman, Oracle, Disciple of Varashta
* 30+ new support gems
* Abyss added to core game
* Balance changes
* Endgame adjustments

## New items
### Gems
#### Active
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND skill_gems.gem_tier <> 0
  AND items.release_version LIKE "0.4.%"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.4.%"
  AND skill_gems.gem_tags HOLDS NOT "Lineage"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Lineage supports
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.4.%"
  AND skill_gems.gem_tags HOLDS "Lineage"
  AND (items.is_drop_restricted = FALSE 
  OR items.drop_text NOT LIKE "%Xipocado%")
|str=1
|int=1
|dex=1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "0.4.%"
  AND items.drop_enabled = TRUE
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.4.%"
  AND (items.is_drop_restricted = FALSE 
  OR items.drop_text NOT LIKE "%Atziri, the Red Queen%")
|large=1
|stat=1
}}

## Videos
{{#ev:youtube|R4c0znfzdBQ|300}}
{{#ev:youtube|sxw3m5FyB68|300}}
{{#ev:youtube|7nH1hHyzUSk|300}}

## References
{{reflist|refs=

}}

{{Navbox Expansions}}
