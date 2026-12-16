# Fate of the Vaal league
source: https://www.poe2wiki.net/wiki/Fate_of_the_Vaal_league
last_edit: 2026-12-08T04:17:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Challenge leagues, Fate of the Vaal

{{Event
| name                   = Fate of the Vaal league
| image                  = Fate of the Vaal league banner.png
| type                   = challenge
| release_version        = 0.4.0
| release_date           = 2025-12-12T19:00:00Z
| end_date               = 2026-05-25T21:00:00Z
| standard               = True
| hardcore               = True
| id                     = Fate of the Vaal, Fate of the Vaal, SSF Fate of the Vaal, SSF Fate of the Vaal HC
| links                  = [https://pathofexile2.com/druids Expansion page]
}}

Fate of the Vaal league is an Early Access temporary league. It launched on December 12, 2025 as part of Path of Exile 2: The Last of the Druids in version 0.4.0. It ended on May 25, 2026.

__TOC__

## League content
{{main|Atziri's Temple}}

Ancient Vaal beacons can be found throughout Wraeclast. These beacons can be fueled by the blood of nearby monsters to energize a crystal. After energizing 6 crystals, a portal will open that leads to Atziri's Temple, the labyrinthine Lira Vaal. Energized crystals grant the ability to place paths and rooms in the Temple to modify its layout. Certain rooms can interact with other nearby rooms, increasing their tier and the rewards they contain. After placing the rooms, you can explore the Temple to loot its treasures. After the Temple is explored, time will destabilize and collapse parts of the Temple's layout.

Later on, you will gain the ability to enter the Temple in the past, just before the Vaal Cataclysm occurred. The past version of the Temple adds new rooms, including the chamber of the Royal Architect, and medallions used to further manipulate the Temple layout. Eventually, you will be able to access the chambers of Queen Atziri, the league's pinnacle boss.

While exploring the temple, take hold of ancient Vaal treasures and technology that modify items and even your own body in new ways.
* Various currency items/crafting benches allow you to corrupt an item a second time, if you are willing to risk its destruction
* Infusers can further enhance an equipment's quality, at the risk of corrupting it
* Cultivated Vaal uniques: Using a Vaal Cultivation Orb mutates Vaal uniques to have one or more of their modifiers replaced by exclusive Vaal cultivation modifiers.
* A new type of soul core: Ancient Soul Cores.
* Mechanical transcendent limbs grant passive modifiers until your next death.

## New items
### Currency
{{Item table
|where = items.class_id = "StackableCurrency"
  AND items.release_version LIKE "0.4.%"
  AND (items.drop_text LIKE "%Atziri's Temple%"
  OR items.drop_text LIKE "%Atziri, the Red Queen%")
|large=1
|description=1
|drop_text=1
}}

### Unique items
{{Item table
|where = items.rarity = "Unique"
  AND items.release_version LIKE "0.4.%"
  AND items.drop_text LIKE "%Atziri, the Red Queen%"
|large=1
|stat=1
}}

### Lineage supports
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND items.release_version LIKE "0.4.%"
  AND skill_gems.gem_tags HOLDS "Lineage"
  AND (items.drop_text LIKE "%Xipocado%"
OR items.drop_text LIKE "%Atziri%")
|str=1
|int=1
|dex=1
}}

{{Navbox Fate of the Vaal}}
{{Navbox Challenge Leagues}}
