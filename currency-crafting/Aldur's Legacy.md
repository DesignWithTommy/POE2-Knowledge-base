# Aldur's Legacy
source: https://www.poe2wiki.net/wiki/Aldur%27s_Legacy
last_edit: 2026-12-12T08:30:23Z
categories: Base items, Runes

{{Item
|rarity_id                               = normal
|name                                    = Aldur's Legacy
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|flavour_text                            = The true power of the Knights of the Sun came not from
force of arms, nor cleverness of artifice. Its beating heart
was the valour and determination of the heroes of old.
|drop_level                              = 65
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneWarpingOlrothsLegacy
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = All Equipment: When socketed into a Unique Kalguuran or Ezomyte item, destroys the item to create a Rune imbued with that item's power
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Aldur's Legacy is a rune that when socketed to a compatible Ezomyte or Kalguuran unique item, destroys the item to create a rune that grants an effect based on the sacrificed unique.

## Mechanics
Aldur's Legacy runes have a shared limit of one and they cannot be socketed into the same unique it is derived from.

## List of Aldur's Legacy runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "%Legacy of%"
|augment_stats=1
}}

### Legacy runes
{{Item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "%Legacy of%"
  AND items.drop_enabled = false
|augment_stats=1
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Runes created by Aldur's Legacy can no longer be socketed into the same Unique item they came from.
* Aldur's Legacy Runes are now Socket-Bound. Because of this change, Legacy Runes can no longer be socketed in the Martial Artist Runic Meridian Tattoos. Martial Artists can enter the /reclaimsocketboundtattooedrunes chat command to reclaim Legacy Runes that have been Tattooed.
* Added 7 new Aldur's Legacy Runes.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
