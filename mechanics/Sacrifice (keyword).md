# Sacrifice (keyword)
source: https://www.poe2wiki.net/wiki/Sacrifice_%28keyword%29
last_edit: 2025-10-10T13:07:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Keywords

{{Keyword infobox|Sacrifice}}
Sacrifice is a keyword that refers to effects which deduct a certain amount of life, mana, or energy shield when it triggers. You must have enough of the resource to be able to sacrifice that amount, but it is not treated as part of a skill's cost.

## Mechanics
You cannot sacrifice your own Life to kill yourself, but you can sacrifice life from other non-player entities to kill them.

## Skill gems
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem", "Support Skill Gem")
  AND items.stat_text LIKE "%sacrifice%"
|gem_tier = 1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%sacrifice%" AND items.stat_text NOT LIKE "%Everlasting Sacrifice%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}
