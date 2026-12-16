# Flesh Crucible
source: https://www.poe2wiki.net/wiki/Flesh_Crucible
last_edit: 2026-09-22T09:27:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Fate of the Vaal, Unique jewels

{{Item
|rarity_id                               = unique
|name                                    = Flesh Crucible
|class_id                                = Jewel
|base_item                               = Diamond
|explicit1                               = &lt;Keystone Passive Skill&gt;
|explicit2_text                               = 
|explicit2_random_list                   = {{Item random list mods|where=mods.generation_type=3 AND mods.id LIKE "UniqueVivisectionPrice%" AND mods.tags HOLDS NOT "mutatedunique_vaal"}}
|flavour_text                            = "Never mind the pain, it's only... making room. Unrelated fact,
a person can live a normal life with just one kidney. Or just one
lung. You never know what Vaal technology will cost you..."
|jewel_limit                             = 1
|drop_text                               = Can drop from Atziri's Vault in Atziri's Temple after defeating Atziri, the Red Queen.
|is_drop_restricted                      = true
|is_corrupted                            = true
|release_version                         = 0.4.0
}}

Flesh Crucible is a unique Diamond.

## Mechanics
: This jewel grants a random keystone's effects but does not allocate the actual keystone itself. Allocating the keystone on the passive skill tree will not grant any additional benefits.

: This jewel also rolls a random penalty modifier:

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.generation_type=3 AND mods.id LIKE "UniqueVivisectionPrice%" AND mods.tags HOLDS NOT "mutatedunique_vaal"
|orderBy = mods.id ASC
|stat_text=1
|name=1
}}

## Vaal cultivation modifiers
A Vaal Cultivation Orb (or its crafting bench equivalent) can be used on a {{c|corrupted|Corrupted}} Flesh Crucible to replace its explicit modifier(s) with a random Vaal cultivation modifier:

{| class="wikitable sortable"
! Vaal cultivation modifier
|-
| {{ml|UniqueMutatedVaalRandomKeystoneFromTable}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceLife}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceDefences}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceMana}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceSpirit}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceDamage}}
|-
| {{ml|UniqueMutatedVaalVivisectionPriceMovementSpeed}}
|}

It is possible to have the same keystone be rolled twice, though this has no functional benefit.

{{Item acquisition}}

## Trivia
This item's flavour text is identical to The Last to Die's dialogue about the Viscera Cauldron from Path of Exile's Scourge league.

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Fate of the Vaal}}
{{Navbox Unique Items}}
