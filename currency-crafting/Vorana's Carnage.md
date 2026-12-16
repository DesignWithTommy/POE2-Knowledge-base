# Vorana's Carnage
source: https://www.poe2wiki.net/wiki/Vorana%27s_Carnage
last_edit: 2026-09-04T13:59:31Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Expedition, Items with improper modifiers, Runes

{{Item
|rarity_id                               = normal
|name                                    = Vorana's Carnage
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|flavour_text                            = Vorana the Irrepressible never once recruited. The Black
Scythe Mercenaries were entirely composed of men and
women who had seen her relentless will to fight - and
thought to themselves, "I would follow her anywhere."
|drop_level                              = 65
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneWarpingBerserkerInfluence
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_limit                           = 1
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = Helmets: Can roll Berserking modifiers
|augment_stat_text_bonded                = Helmets: Gain 2 Rage on Melee Hit
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
|implicit1_text                          = {{c|white|Socket-bound}}
}}

Vorana's Carnage is a rune that adds an enchantment modifier to equipment it is socketed into.

## List of Berserking modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.id LIKE "%BerserkInfluence%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.4|
* The following Augments can no longer be socketed into Augment Sockets on Corrupted or Sanctified items, as those items would not be able to be modified: Astrid's Creativity, Katla's Gloom, Kolr's Hunt, Medved's Tending, Raven-Touched Shard, Serle's Triumph, Thrud's Might, Uhtred's Sidereus, and Vorana's Carnage.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Runes of Aldur}}
