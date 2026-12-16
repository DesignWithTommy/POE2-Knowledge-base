# Betrayal of Aldur
source: https://www.poe2wiki.net/wiki/Betrayal_of_Aldur
last_edit: 2026-09-04T13:50:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Items with improper modifiers, Runes

{{Item
|rarity_id                               = normal
|name                                    = Betrayal of Aldur
|class_id                                = SoulCore
|size_x                                  = 1
|size_y                                  = 1
|flavour_text                            = Aldur made a choice to share the art of runesmithing
with all those who would seek the craft. He knew it
might be used for ill, even by his own descendants...
|drop_level                              = 65
|tags                                    = rune, default
|metadata_id                             = Metadata/Items/SoulCores/RuneConvertChaos
|help_text                               = Place into an empty Augment Socket in a Weapon or Armour to apply its effect to that item. Once socketed it cannot be retrieved but can be replaced by other Augment items.
|stack_size                              = 10
|stack_size_currency_tab                 = 5000
|augment_type_id                         = Rune
|augment_type                            = Rune
|augment_stat_text                       = Weapon: Transforms all Fire, Cold and Lightning modifiers on the item into equivalent Chaos modifiers
|augment_stat_text_bonded                = Weapon: 25% increased Chaos Damage
|drop_text                               = Can be obtained by completing a Verisium Remnant with a specific runeshape combination.
|is_drop_restricted                      = true
|release_version                         = 0.5.0
|implicit1_text                          = {{c|white|Socket-bound}}
}}

Betrayal of Aldur is a rune that adds an exclusive enchantment modifier to equipment it is socketed into.

## Mechanics
Betrayal of Aldur will convert explicit modifiers that grant fire, cold, or lightning damage into a custom chaos damage modifier of the equivalent tier.

### List of converted modifiers
{{Modifier table
|q_where=
  mods.id LIKE "%Converted%Chaos%" AND mods.id NOT LIKE "%Abyss%" AND mods.id NOT LIKE "%Alloy%"
  AND mods.generation_type=1
|generation_type=1
|stat_text=1
|level=1
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
