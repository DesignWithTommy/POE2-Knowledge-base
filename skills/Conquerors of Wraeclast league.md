# Conquerors of Wraeclast league
source: https://www.poe2wiki.net/wiki/Conquerors_of_Wraeclast_league
last_edit: 2026-12-15T03:55:20Z
categories: Articles with missing files, Challenge leagues, Conquerors of Wraeclast, Pages with broken skill links

{{Event
| name                   = Conquerors of Wraeclast league
| image                  = Conquerors of Wraeclast banner.png
| type                   = challenge
| release_version        = 1.0.0
| release_date           = 2026-12-11T19:00:00Z
| end_date               = 
| standard               = True
| hardcore               = True
| id                     = Conquerors of Wraeclast, Conquerors of Wraeclast, SSF Conquerors of Wraeclast, SSF Conquerors of Wraeclast HC
| links                  = 
}}

Conquerors of Wraeclast league is a temporary league. It will launch on December 11, 2026 as part of Path of Exile 2's full release (Version 1.0.0).

__TOC__

## League content
{{main|Conquerors of Wraeclast}}

Conquerors of Wraeclast has the player raise an army to wage battle against various factions of Wraeclast.

After rescuing Varric, you will be able to start recruiting soldiers to your army. During the campaign, you can find many potential recruits scattered throughout Wraeclast at various Points of Interest that you must rescue from enemies. Once rescued, they will join your army, provided you pay their Gold cost. You will also find caches of Supplies guarded by enemies, which you will need to fuel your army. Once you have assembled a sufficiently large army, you can take them to assault a stronghold of an enemy army. You will need to both create an effective composition to counter the enemy forces and fight the enemy forces yourself in the front lines. After defeating the enemy's army, enter the stronghold and defeat their commander for loot.

In the endgame, you will be able to build a Castle to act as a base of operations for your army. From there, you can grow your army by creating new buildings using Supplies, which generate troops in real time that you can recruit using Gold, and use them to conquer strongholds of other factions for more loot and uncover the schemes of the secretive vampiric Sanguar bloodline. Rewards include crafting currencies that allows you to Forgemark a specific modifier on an item to replace it with a new fractured mod, and the ability to recruit special commanders that can run maps on the Atlas for you.

In addition, once the endgame questline is completed, you will be able to compete with players from other factions for control of Wraeclast. Players can lay siege and take castles from other factions for item rarity bonuses for you and other players in your faction and the ability to access maps with special rewarding modifiers. You will also be able to access maps near friendly castles from across the Atlas.

## New items
### Base items
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore")
  AND items.rarity_id = "normal"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text LIKE "%Conqueror%"
  OR items.drop_text LIKE "%Severa%")
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text LIKE "%Conqueror%"
  OR items.drop_text LIKE "%Sevira%")
|large=1
|stat=1
|inherent_skills=1
}}

### Currencies
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text LIKE "%Conqueror%"
  OR items.name LIKE "%Bloodvial%"
  OR items.drop_text LIKE "%Severa%")
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

### Quest items
{{Item table
|where = items.class_id = "QuestItem"
  AND items.release_version LIKE "1.0.%"
  AND (items.drop_text LIKE "%Conqueror%"
  OR items.drop_text LIKE "%Severa%")
|orderBy = items.class_id, items.metadata_id, items.name
|large=1
|description=1
}}

## Challenges and rewards
{{main|List of Conquerors of Wraeclast league challenges}}

The Conquerors of Wraeclast league includes 8 optional challenges. Completing them awards the following cosmetic items:
{{#lsth:List of Conquerors of Wraeclast league challenges|Rewards}}

## Videos
{{#ev:youtube|NVLdP41VBfk}}

## Trivia
The Conquerors of Wraeclast mechanic was inspired by Heroes of Might and Magic.

{{Navbox Conquerors of Wraeclast}}
{{Navbox Challenge Leagues}}
