# Banner
source: https://www.poe2wiki.net/wiki/Banner
last_edit: 2026-12-14T04:01:56Z
categories: Articles with missing files, Game mechanics, Gem tags, Item tables without results

{{Keyword infobox|Banner}}
Banners are a type of skill that place down a banner that provides an aura. Most Banners require Glory to place down, which is gained by hitting enemies with an attack.

## Mechanics
Activating a Banner skill will place down that Banner in your current position, granting an aura with a base radius of 6 metres to allies around it. Only one of each Banner can be placed at a time.

## Related skills
The following skills have the Banner gem tag:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Banner"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND skill_gems.gem_tags HOLDS "Banner"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Banner" OR skill_gems.gem_description LIKE "%banner%")
}}

## Related unique items
{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%banner%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
These passive skills are related to Banners.
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%banner%"
}}

### Ascendancy passive skills
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%Banner%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Banner Skills no longer have a shared global limit and are now limited to 1 per type of Banner. 
* They now require 100 Glory to use (previously 200), and Banners now generate half as much Glory per Hit.
* Banners Skills now have a 10 second duration at all gem levels (previously 6-9.8 seconds at levels 4-20), and the Banner Aura radius is now 4.5-6.1 metres at gem levels 4-20 (previously 6 metres at all gem levels). 
* Banner Skills now generate 50% less Glory from attacking Unique Monsters.
}}
{{Version history table row|0.5.0|
* Defiance Banner, Dread Banner, and War Banner no longer have a Movement Speed penalty during use. Now have a Banner Aura base radius of 6 metres (previously 4.5).
}}
{{Version history table row|0.3.0|
* Banners no longer gain Valour (or have any other Valour related stats), but instead generate Glory when you attack enemies. They all require 200 Glory to place. Unlike other Glory-based skills, Banners can gain Glory while the Banner is placed. All sources of Banner Valour Gained have been replaced with Banner Glory Generated.
* Banners now have a global limit of 1 allowed to be placed, but there are ways on the Passive Tree or the Tactician Ascendancy to increase this.
}}
{{Version history table row|0.2.0c|
* Fixed a bug where Banners were not providing their benefits to players when placed.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}

{{sister|poewiki}}
