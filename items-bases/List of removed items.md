# List of removed items
source: https://www.poe2wiki.net/wiki/List_of_removed_items
last_edit: 2025-11-11T15:07:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Removed item lists

{{Mbox|text=Please add missing items by going to its main item page, then set is_in_game = false and removal_version  = x.y.z in the {{tlx|item}}-template.}}

This is a list of items that have been removed from the game entirely. It is not possible to obtain any of these items.

{{Item table
|where = items.is_in_game = false
  AND items.removal_version IS NOT NULL
  AND items.class_id NOT IN ("Map", "Microtransaction")
|orderBy = items.class_id, items.name
|class=1
|version=1
|rarity=1
}}

## See also
* List of drop-disabled items

{{Sister|poewiki}}
