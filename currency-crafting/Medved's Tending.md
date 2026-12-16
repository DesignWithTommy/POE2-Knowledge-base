# Medved's Tending
source: https://www.poe2wiki.net/wiki/Medved%27s_Tending
last_edit: 2026-12-11T12:40:12Z
categories: Base items, Expedition, Items with improper modifiers, Runes

{{Item
|rarity_id                               = normal
|name                                    = Medved's Tending
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|flavour_text                            = Before they joined the expedition, the Druids of the
Circle offered sanctuary to all. Criminals, dissidents,
and the unwanted could walk a path to redemption.
|drop_level                              = 65
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneWarpingSoulInfluence
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_limit                           = 1
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = Body Armours: Can roll Soul modifiers
|augment_stat_text_bonded                = Body Armours: 3% increased maximum Life
3% increased maximum Mana
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
|implicit1_text                          = {{c|white|Socket-bound}}
}}

Medved's Tending is a rune that adds an enchantment modifier to equipment it is socketed into.

## List of Soul modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.id LIKE "%SoulInfluence%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Soul Modifiers available on Body Armours with Medved's Tending socketed now grant 1–15% increased Life, Mana or Spirit (previously 1–20%).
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
