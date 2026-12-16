# Runes of Aldur league
source: https://www.poe2wiki.net/wiki/Runes_of_Aldur_league
last_edit: 2026-12-08T10:05:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Challenge leagues, Expedition

{{Event
| name                   = Runes of Aldur league
| image                  = Runes of Aldur league banner.png
| type                   = challenge
| release_version        = 0.5.0
| release_date           = 2026-05-29T19:00:00Z
| end_date               = 2026-12-07T22:00:00Z
| standard               = True
| hardcore               = True
| id                     = Runes of Aldur, Runes of Aldur, SSF Runes of Aldur, SSF Runes of Aldur HC
| links                  = [https://pathofexile2.com/ancients Expansion page]
}}

Runes of Aldur league is an Early Access temporary league. It launched on May 29, 2026 as part of Path of Exile 2: Return of the Ancients expansion in version 0.5.0. It runs concurrently with the Forbidden Rites event league, and ended on December 7, 2026.

__TOC__

## League content
Players will encounter Farrow, who is studying the runes inscribed into Remnants. These remnants can be inscribed with a runeshape combination to activate them, causing it to raise monsters from the dead and empowering them. Different combinations of runes will empower the risen monsters in various ways and affect the reward granted by the encounter. Remnants with a capacity for longer runeshape combinations allows for greater challenges and greater rewards.

Remnants can contain Verisium, which is used in Runeforging to alter equipment in new ways. Runeforging an armour will add or convert some of its defence values into Runic Ward, a special type of defence that absorbs damage to protect you from death if your life falls below 1. Once unlocked, Runeforging can be performed on low level unique items to improve their base damage or defense values.

Different runeshape combinations allow for the creation of a wide range of items, such as Kalguuran gem, which have no attribute requirements and use Ward as their skill cost or scale with Runic Ward in some way, exclusive runes, alloys that add a crafted modifier to equipment, or fluxes that alter an item's resistances.

Remnants can also be found in Expedition encounters, adding its effects to each subsequent explosion in the chain.

Changes and additions made to Expedition and Runes of Aldur in Version 0.5.5 do not apply to Runes of Aldur league, such as Expedition Tablets.

## New items
### Currency
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.5.%"
  AND (items.drop_text LIKE "%Aldur%"
  OR items.drop_text LIKE "%Remnant%")
  OR items.name LIKE "%Starlit Ore%"
  OR items.name LIKE "%Triskelion%"
  AND items.release_version NOT LIKE "0.5.5%"
|large=1
|description=1
|drop_text=1
}}

### Kalguuran gems
{{Drop enabled gem table
|where=items.tags HOLDS "Runeforged" AND skill_gems.gem_tags HOLDS NOT "lineage"
AND items.release_version NOT LIKE "0.5.5%"
|mana=1
|cast_time=1
}}

### Runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.release_version LIKE "0.5.%"
  AND (items.drop_text LIKE "%remnant%" OR items.drop_text LIKE "%Aberration%")
AND items.release_version NOT LIKE "0.5.5%"
|large=1
|drop_level=1
|augment_stats=1
|drop_text=1
}}

### Unique items
{{Drop enabled unique item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.5.%"
  AND items.drop_text LIKE "%Aldur%"
  OR items.drop_text LIKE "%Starlit Ore%"
  OR items.drop_text LIKE "%Mana Rune%"
  OR items.drop_text LIKE "%Aberration%"
  OR items.name LIKE "%Loreweave%"
  OR items.name LIKE "%Uhtred%"
 AND items.release_version NOT LIKE "0.5.5%"
|large=1
|stat=1
}}

### Omens
{{Item table
|where = items.class_id = "Omen"
  AND items.release_version LIKE "0.5.%"
  AND items.name LIKE "%Saga%"
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Quest items
{{Item table
|where = items.class_id = "QuestItem"
  AND items.release_version LIKE "0.5.%"
  AND (items.name LIKE "%'s Boon%"
  OR items.name LIKE "%Mana Rune%"
  OR items.name LIKE "%Triskelion%")
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

## Challenges and rewards
{{main|List of Runes of Aldur league challenges}}

The Runes of Aldur league includes 8 optional challenges. Completing them awards the following cosmetic items:
{{#lsth:List of Runes of Aldur league challenges|Rewards}}

{{Navbox Runes of Aldur}}
{{Navbox Challenge Leagues}}
