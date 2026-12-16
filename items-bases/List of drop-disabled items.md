# List of drop-disabled items
source: https://www.poe2wiki.net/wiki/List_of_drop-disabled_items
last_edit: 2026-12-09T22:20:00Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item tables without results, Removed item lists

{{Mbox|text=Please add missing items by going to its main item page, then set drop_enabled = false and removal_version  = x.y.z in the {{tlx|item}}-template.}}
Certain items have been removed from the drop table, usually because they were replaced with another item. These items can only be obtained by trading with other players in a permanent league.

{{Item table
|where = items.drop_enabled = false
  AND items.is_in_game = true
  AND (items.removal_version IS NOT NULL AND NOT (items.removal_version LIKE '1.0%' OR items.removal_version LIKE '0.%'))
  AND items.class_id NOT IN ("Microtransaction")
|orderBy = items.removal_version DESC, items.class_id, items.name
|class=1
|version=1
|rarity=1
}}

## Early Access standard only
{{Item table
|where = items.drop_enabled = false
  AND items.is_in_game = true
  AND (items.removal_version IS NOT NULL AND items.removal_version LIKE '1.0%' OR items.removal_version LIKE '0.%')
  AND items.class_id NOT IN ("Microtransaction")
|orderBy = items.removal_version DESC, items.class_id, items.name
|class=1
|version=1
|rarity=1
}}

{{Sister|poewiki}}
