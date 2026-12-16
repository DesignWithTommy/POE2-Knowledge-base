# Path of Exile 2: The Third Edict
source: https://www.poe2wiki.net/wiki/Path_of_Exile_2%3A_The_Third_Edict
last_edit: 2026-09-23T23:51:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Expansions

{{Event
| name                   = The Third Edict
| type                   = expansion
| release_version        = 0.3.0
| release_date           = 2025-08-29T19:00:00Z
| links                  = [https://pathofexile2.com/edict Expansion page]
}}

Path of Exile 2: The Third Edict is the second Early Access expansion for Path of Exile 2. It was officially announced by Grinding Gear Games on August 14, 2025 and released on August 29, 2025 with version 0.3.0 alongside Rise of the Abyssal league. 

This expansion introduces Act 4, alongside the removal of Cruel difficulty, being replaced with three Interlude acts to temporarily bridge the gap to endgame. It also introduces a number of gameplay changes, such as the sprinting mechanic, a rework to the support gem system, which removes the limit on the number of duplicate support gems and adds special Lineage support gems, new tiered currency items and adjustments to crafting items. It also implements asynchronous trading into the game.

{{TOC right}}

## Features
* Act 4 added
* New temporary interlude acts; Cruel difficulty removed
* Gameplay & balance changes
** Added Sprinting
** Added Deflection stat
** Minion accuracy removed
* Support gem rework
** Removed maximum limit of one per gem
** New tiered support gems
** New Lineage Support Gems
* Crafting changes
** Exceptional item bases
** New tiered currency items
** Essences reworked
** New Omens
* Endgame changes
** Waystone affix system reworked
** Pinnacle content access & difficulty adjustments
* Asynchronous trading system

## New items
### Gems
#### Active
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND skill_gems.gem_tier <> 0
  AND items.release_version LIKE "0.3.%"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.3.%"
  AND skill_gems.gem_tags HOLDS NOT "Lineage"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Lineage support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.3.%"
  AND skill_gems.gem_tags HOLDS "Lineage"
|str=1
|int=1
|dex=1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "0.3.%"
  AND items.drop_enabled = TRUE
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.3.%"
  AND ((items.drop_text NOT LIKE "%Abyss%" 
  AND items.drop_text NOT LIKE "%Kulemak%")
  OR items.is_drop_restricted = false)
|large=1
|stat=1
}}

### Basic currencies
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.3.%"
  AND items.name NOT LIKE "%Essence of%"
  AND items.name NOT LIKE "% Splinter"
  AND items.description NOT LIKE "%desecrate%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Essences
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.3.%"
  AND items.name LIKE "%Essence of%"
  AND items.drop_text NOT LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Omens
{{Item table
|where = items.class_id IN ("StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey")
  AND items.release_version LIKE "0.3.%"
  AND items.name LIKE "%Omen%"
  AND items.drop_text NOT LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Miscellaneous items
{{Item table
|where = items.class_id IN ("StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey")
  AND items.release_version LIKE "0.3.%"
  AND items.name NOT LIKE "%Essence of%"
  AND items.name NOT LIKE "%Omen%"
  AND items.drop_text NOT LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|help_text=1
}}

### Quest items
{{Item table
|where = items.class_id = "QuestItem"
  AND items.release_version LIKE "0.3.%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

## Videos
{{#ev:youtube|xIhIXv9b7Qo|300}}
{{#ev:youtube|KiA_IFmidOQ|300}}
{{#ev:youtube|UTPVg8sD-Lc|300}}
{{#ev:youtube|enc3k1QxFcw|300}}

{{#ev:youtube|p-g4zWgUjUI|||OST: Way of the Chieftain}}

## References
{{reflist|refs=

}}

{{Navbox Expansions}}
