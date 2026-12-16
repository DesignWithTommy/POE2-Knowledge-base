# Path of Exile 2: Dawn of the Hunt
source: https://www.poe2wiki.net/wiki/Path_of_Exile_2%3A_Dawn_of_the_Hunt
last_edit: 2026-09-23T23:50:58Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Expansions, Pages with broken skill links

{{Redirect|Dawn of the Hunt|the challenge league|Dawn of the Hunt league}}

{{Event
| name                   = Dawn of the Hunt
| type                   = expansion
| release_version        = 0.2.0
| release_date           = 2025-04-04T19:00:00Z
| links                  = [https://www.pathofexile2.com/hunt Expansion page]
}}

Path of Exile 2: Dawn of the Hunt, is the first Early Access expansion for Path of Exile 2. It was officially announced by Grinding Gear Games on March 11, 2025 and launched on April 4, 2025 with version 0.2.0 alongside Dawn of the Hunt league. It ends on August 26, 2025. 

The expansion adds the Huntress character class, spears, new Ascendancy classes, Azmerian wisps and Rogue Exiles, and improvements and additions to the endgame. Notably, while there was an option to play in a new league and economy, all content added in this expansion was also added to the Early Access Standard league.

{{TOC right}}

## Features
* New playable class: Huntress
* New weapon class: Spears
* New Ascendancy classes: Ritualist, Amazon, Smith of Kitava, Tactician, Lich
* 100+ new support gems
* New unique items
* Rogue exiles
* Azmerian wisps
* New crafting items
** New socketable item class: Talismans
* New endgame mechanics
* Endgame mechanics rework & changes
** Reworked Atlas quest progression
** Added Cleansed maps
** Added revives to maps

## New items
### Gems
#### Active
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND skill_gems.gem_tier <> 0
  AND items.release_version LIKE "0.2.%"
|gem_tier = 1
}}

#### Support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.2.%"
|gem_tier = 1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "MapFragment", "Idol")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "0.2.%"
  AND items.drop_enabled = TRUE
  AND items.class_id NOT LIKE "Omen"
  AND items.class_id NOT LIKE "VaultKey"
  AND items.class_id NOT LIKE "Flail"
  AND items.class_id NOT LIKE "%Axe%"
  AND items.class_id NOT LIKE "%Sword%"
  AND items.class_id NOT LIKE "%Dagger%"
  AND items.name NOT LIKE "%Rotten Satchel Charge%"
|orderBy = items.size_y, items.class_id
|stat=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.2.%"
|large=1
|stat=1
}}

### Miscellaneous items
{{Item table
|where = (items.class_id = "StackableCurrency" OR items.class_id = "MapFragment" OR items.class_id LIKE "Omen" OR items.class_id  LIKE "VaultKey")
  AND items.release_version LIKE "0.2.%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Augments
{{Item table
|where = items.class_id LIKE "SoulCore"
  AND items.release_version LIKE "0.2.%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|augment_stats=1
}}

## Videos
{{#ev:youtube|sdT4UZS6kRg|||OST: Dawn of the Hunt Trailer}}

## References
{{reflist|refs=

}}

{{Navbox Expansions}}
