# Thrud's Might
source: https://www.poe2wiki.net/wiki/Thrud%27s_Might
last_edit: 2026-12-11T11:38:03Z
categories: Base items, Expedition, Items with improper modifiers, Runes

{{Item
|rarity_id                               = normal
|name                                    = Thrud's Might
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|flavour_text                            = Thrud cared for neither diplomacy nor treaty. To end
the ravaging of distant corners of Middengard, Aldur
challenged him to a duel. With runes, Aldur fought him
to a stalemate. Now power... that, Thrud could respect.
|drop_level                              = 65
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneWarpingDestructionInfluence
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_limit                           = 1
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = Weapon: Can roll Destruction modifiers
|augment_stat_text_bonded                = Weapon: +5% to all Elemental Resistances
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
|implicit1_text                          = {{c|white|Socket-bound}}
}}

Thrud's Might is a rune that adds an enchantment modifier to equipment it is socketed into.

## List of Destruction modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.id LIKE "%DestructionInfluence%" 
  AND NOT (mods.id LIKE "%Critical%" OR mods.id LIKE "%Speed%")
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

### Legacy mods
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.id LIKE "%DestructionInfluence%" 
  AND (mods.id LIKE "%Critical%" OR mods.id LIKE "%Speed%")
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Thrud's Might rune no longer allows items it is socketed into to roll increased speed or critical modifier magnitudes.
}}
{{Version history table row|0.5.4|
* The Thrud's Might rune no longer allows items it is socketed into to roll increased speed or critical modifier magnitudes.
}}
{{Version history table row|0.5.4|
* The following Augments can no longer be socketed into Augment Sockets on Corrupted or Sanctified items, as those items would not be able to be modified: Astrid's Creativity, Katla's Gloom, Kolr's Hunt, Medved's Tending, Raven-Touched Shard, Serle's Triumph, Thrud's Might, Uhtred's Sidereus, and Vorana's Carnage.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Runes of Aldur}}
