# Regeneration
source: https://www.poe2wiki.net/wiki/Regeneration
last_edit: 2025-09-22T13:49:22Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Pages with broken skill links, Resources

Regeneration is a form of recovery method for some resources, most commonly life and mana. Regeneration gives the appropriate resource a constant recovery per second rate.

## Mechanics
Player characters innately have a mana regeneration rate equal to 4% of their maximum mana per second.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%regen%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%regen%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%regen%"
}}
## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%regen%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Unique Items
### Life regeneration
{{Drop enabled unique item table
|where= items.stat_text LIKE "%regen%life%" OR items.stat_text LIKE "%life%regeneration%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana regeneration
{{Drop enabled unique item table
|where= items.stat_text LIKE "%regen%mana%" OR items.stat_text LIKE "%mana%regeneration%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Other
{{Drop enabled unique item table
|where= items.stat_text LIKE "%regen%"
  AND NOT (items.stat_text LIKE "%regen%life%" OR items.stat_text LIKE "%life%regeneration%" OR items.stat_text LIKE "%regen%mana%" OR items.stat_text LIKE "%mana%regeneration%")
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

{{sister|poewiki}}
