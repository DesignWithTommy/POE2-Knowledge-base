# Path of Exile 2: Return of the Ancients
source: https://www.poe2wiki.net/wiki/Path_of_Exile_2%3A_Return_of_the_Ancients
last_edit: 2026-09-26T07:13:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Expansions

{{Event
| name                   = Return of the Ancients
| type                   = expansion
| release_version        = 0.5.0
| release_date           = 2026-05-29T19:00:00Z
| links                  = [https://pathofexile2.com/ancients Expansion page]
}}

Path of Exile 2: Return of the Ancients is the fourth and final Early Access expansion for Path of Exile 2. It was officially announced by Grinding Gear Games on May 7, 2026 and released on May 29, 2026 with version 0.5.0 alongside Runes of Aldur league. 

The highlight of this expansion is an overhaul to the endgame experience. It introduces a brand new endgame storyline with a revamped Atlas, a brand new fully allocatable Atlas passive skill tree with Atlas specialization, and new pinnacle bosses. In addition, various endgame mechanics have been reworked, giving them new questlines, new progression systems, and new and improved rewards.

For Version 0.5.5, Path of Exile 2 ran the Forbidden Rites event until the game's 1.0 release.

{{TOC right}}

## Lore
In the wake of the corruption left by the Beast, ancient and colossal Precursor structures emerge from beneath the land to purge Wraeclast and wipe away the corruption. Explore the Precursor Fortress and uncover the secrets of the Precursors and even the origins of Divinity itself.

## Features
* Atlas endgame overhaul
* New endgame quests
** Legacy of the Precursors
** Keepers of the Flame
** Strange Reflection
** Legacy of the Maji
** The Grand Expedition
** Abyssal Power
* 15 new endgame & pinnacle bosses
* 30 new endgame areas
* New Atlas passive skill tree
** Atlas Masters
* Breach, Delirium, Expedition, and Ritual rework
* New Ascendancy classes: Spirit Walker and Martial Artist
* 40 new uniques
* Atziri's Temple added to core game
* In-game Build Planner
* Streamlined Act area navigation

### 0.5.5 Update
* Forbidden Rites event
* Trial of Chaos improvements
* Runes of Aldur added to core game
* Abyss Ravines
* Faster Atlas tree progression

## New items
### Gems
#### Support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.5.%"
  AND skill_gems.gem_tags HOLDS NOT "Lineage"
  AND items.tags HOLDS NOT "runeforged"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Lineage supports
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.5.%"
  AND skill_gems.gem_tags HOLDS "Lineage"
|str=1
|int=1
|dex=1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "0.5.%"
  AND items.drop_enabled = TRUE
  AND (items.drop_text NOT LIKE "%Aldur%" AND items.drop_text NOT LIKE "%Remnant%")
  AND items.name NOT LIKE "Sacred Bloom"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.5.%" 
  AND (items.drop_text NOT LIKE "%Aldur%"
  AND items.drop_text NOT LIKE "%Starlit Ore%"
  AND items.drop_text NOT LIKE "%Mana Rune%"
  AND items.drop_text NOT LIKE "%Aberration%")
  AND items.name NOT LIKE "%Loreweave%"
  AND items.name NOT LIKE "%Runeseeker's Call%"
  AND items.name NOT LIKE "%Uhtred%"
|large=1
|stat=1
|inherent_skills=1
}}

### Basic currencies
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.5.%"
  AND items.name NOT LIKE "%Liquid%"
  AND (items.drop_text NOT LIKE "%Aldur%" AND items.drop_text NOT LIKE "%Remnant%")
  AND items.name NOT LIKE "%Starlit Ore%"
  AND items.name NOT LIKE "%Flux%"
  AND items.name NOT LIKE "%Triskelion%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Liquid emotions
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.5.%"
  AND items.name LIKE "%Liquid%"
  AND (items.drop_text NOT LIKE "%Aldur%" AND items.drop_text NOT LIKE "%Remnant%")
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Idols
{{Item table
|join = items._pageID=augments._pageID
|where = items.class_id = "SoulCore"
  AND augments.type_id = "Idol"
  AND items.release_version LIKE "0.5.%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|augment_stats=1
}}

### Quest items
{{Item table
|where = items.class_id = "QuestItem"
  AND items.release_version LIKE "0.5.%"
  AND items.name NOT LIKE "%'s Boon%"
  AND items.name NOT LIKE "%Mana Rune%"
  AND items.name NOT LIKE "%Triskelion%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

## Videos
{{#ev:youtube|vkCu3V81N74|300}}
{{#ev:youtube|vxgYGGFNs98|300}}
{{#ev:youtube|tqb4pk3bkbs|300}}

## References
{{reflist|refs=

}}

{{Navbox Expansions}}
