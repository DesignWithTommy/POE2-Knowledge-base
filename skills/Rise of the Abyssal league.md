# Rise of the Abyssal league
source: https://www.poe2wiki.net/wiki/Rise_of_the_Abyssal_league
last_edit: 2026-12-08T04:18:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Abyss, Challenge leagues, Pages with broken skill links

{{Event
| name                   = Rise of the Abyssal league
| image                  = Rise of the Abyssal league banner.png
| type                   = challenge
| release_version        = 0.3.0
| release_date           = 2025-08-29T19:00:00Z
| end_date               = 2025-12-09T21:00:00Z
| standard               = True
| hardcore               = True
| id                     = Rise of the Abyssal, Rise of the Abyssal, SSF Rise of the Abyssal, SSF Rise of the Abyssal HC
| links                  = [https://pathofexile2.com/edict Official Page]
}}

Rise of the Abyssal league is an Early Access temporary league and the first "full league". It launched on August 29, 2025 as part of Path of Exile 2: The Third Edict in version 0.3.0. It ended on December 9, 2025.

__TOC__

## League content
Abysses can be found as green fissures in the ground near packs of monsters. Defeating these monsters will release packs of Abyssals from nearby pits, including Rare monsters with special Abyssal modifiers. These monsters must be defeated to close the Abyss.

Fully closing an abyss will reveal an Abyssal Trove containing exclusive items, and sometimes may provide access to the Abyssal Depths, which contains more Abyssal monsters and rewards.

Occasionally, an Abyss can reward preserved bones that can be used to add special hidden desecrated modifiers. Using the Well of Souls found in Act 2, this modifier can be revealed, providing the option to choose one of three options. The Well of Souls can also affect modifiers on waystones to increase their difficulty and reward. Abysses can also sometimes interact with other nearby Encounter mechanics, such as adding an Abyssal modifier to an imprisoned Essence monster or raising a slain rogue exile as a Lichborn exile.

## New items
### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.3.%"
  AND (items.drop_text LIKE "%Abyss%" OR items.stat_text LIKE "%Desecrate%" 
    OR items.name = "Undying Hate")
|large=1
|stat=1
}}

### Lineage supports
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.3.%"
  AND skill_gems.gem_tags HOLDS "Lineage"
  AND items.drop_text LIKE "%Abyss%"
|str=1
|int=1
|dex=1
}}

### Currencies
{{Item table
|where = items.class_id IN ("StackableCurrency", "Omen", "SoulCore")
  AND items.class_id NOT IN ("SoulCore")
  AND items.release_version LIKE "0.3.%"
  AND items.drop_text LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Augments
{{Item table
|where = items.class_id = "SoulCore"
  AND items.release_version LIKE "0.3.%"
  AND items.drop_text LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|augment_stats=1
}}

### Miscellaneous items
{{Item table
|where = items.rarity != "Unique" AND items.class_id NOT IN ("StackableCurrency", "Omen", "SoulCore", "Active Skill Gem", "Support Skill Gem", "MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad")
  AND items.release_version LIKE "0.3.%"
  AND items.drop_text LIKE "%Abyss%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

{{Navbox Abyss}}
{{Navbox Challenge Leagues}}
