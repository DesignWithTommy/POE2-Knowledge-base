# Masterwork Rune
source: https://www.poe2wiki.net/wiki/Masterwork_Rune
last_edit: 2026-09-04T13:55:29Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Expedition, Runes

{{Item
|rarity_id                               = normal
|name                                    = Masterwork Rune
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 37
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneUpgrade
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = All Equipment: Upgrades a socketed Rune
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
}}

Masterwork Rune is a rune that is used to upgrade certain types of runes.

## Mechanics
A Masterwork Rune can be used on socketed runes that have Lesser and Greater variants. When used on a Greater rune, it will transform it into its Perfect variant. Note that these cannot be used on the "Greater" runes obtained in The Ezomyte Megaliths.

Since the Masterwork Rune can only be used on socketed runes, it cannot upgrade unsocketed runes. However, Perfect runes can be extracted using an Orb of Extraction in order to obtain it as an unsocketed item.

## List of Perfect runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "%Perfect%Rune%"
|large=1
|augment_stats=1
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Runes of Aldur}}
