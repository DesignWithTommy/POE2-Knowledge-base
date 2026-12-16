# Full release
source: https://www.poe2wiki.net/wiki/Full_release
last_edit: 2026-12-15T06:37:36Z
categories: Articles with missing files, Expansions, Item tables without results, Pages with broken skill links, Path of Exile 2

{{Event
| name                   = Path of Exile II Full Release
| image                  = Path of Exile II logo.png
| type                   = expansion
| release_version        = 1.0.0
| release_date           = 2026-12-11T19:00:00Z
| links                  = [https://pathofexile2.com/fullrelease Announcement Page]
}}
The full release of Path of Exile 2 refers to the first release of the game for public download for free and for macOS on December 11, 2026 with Version 1.0.0 alongside the Conquerors of Wraeclast league. It marks the start of the version 1.X series of patches, and the end of the Early Access period.

__TOC__

## New features
The 1.0 release of Path of Exile II includes the addition of the full campaign, introducing Act 5 and Act 6. The Interlude acts which acted as temporary bridge gaps were removed, causing their events to become non-canon; monsters found in these parts of the campaign can still be encountered as map bosses.

1.0 also introduces:
* Swords and the Duelist, along with two of its ascendancy classes.
* Daggers, traps and the Shadow, along with two of its ascendancy classes.

The full release does not include the Marauder and Templar classes or their respective weapons (axes and flails), the third ascendancies for the Duelist, Shadow, Ranger, and Druid, and Trial of the Ancestors.

## Highlights
* Act 5 and 6 added; Interlude removed
* New character classes: Duelist, Shadow
* New weapon classes: Sword, Dagger, Trap
* New ascendancy classes: Knight, Master-at-Arms, Assassin, Infiltrator
* New and reworked support gems
* New & reworked Unique items with new granted skills
* Balance changes
** Ascendancy class rebalance & reworks
** Ammunition skills automatically reload while not loaded
** Banner limit removed
** Added Necrotic Poison
** Corrupted Blood & Impale rework
** Max charm slots increased to 6
** Volatility removed
** Adjustments to skill animation attack times & movement
* Passive skill tree changes
** Passive skill buffs
** Jewel sockets relocated to clusters
** New & reworked Keystones
** Most Critical hit chance nodes removed
** Various added debuff & ailment chance nodes removed
* Endgame changes
** Atlas passive tree size reduction
** New maps and map bosses
* New Champion Rares added to acts
* New quality-of-life changes
** Death Summary system
** Pause menu navigation improvements
** Mouse+Keyboard/Controller hotswapping
** Gem Reshaping
** Permanent character bonus respeccing

## New items
### Gems
#### Active
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND skill_gems.gem_tier <> 0
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Support
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
  AND skill_gems.gem_tags HOLDS NOT "Lineage"
|gem_tier = 1
|str=1
|int=1
|dex=1
}}

#### Lineage supports
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
  AND skill_gems.gem_tags HOLDS "Lineage"
|str=1
|int=1
|dex=1
}}

### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
  AND items.drop_enabled = TRUE
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Drop enabled unique item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
|large=1
|stat=1
|inherent_skills=1
}}

### Currencies
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "1.0.%"
  AND items.drop_text NOT LIKE "%Conqueror%"
  AND items.name NOT LIKE "%Bloodvial%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Augments
{{Item table
|join = items._pageID=augments._pageID
|where = items.class_id = "SoulCore"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|augment_stats=1
}}

### Quest items
{{Item table
|where = items.class_id = "QuestItem"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text NOT LIKE "%Conqueror%"
  AND items.drop_text NOT LIKE "%Sevira%"
  OR items.drop_text IS NULL)
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

## See also
* Version history

## Videos
## References
{{reflist}}

{{Navbox Expansions}}
