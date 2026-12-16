# Altered Collarbone
source: https://www.poe2wiki.net/wiki/Altered_Collarbone
last_edit: 2026-06-20T16:02:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Breach, Currency items, Items without a release version

{{Item
|rarity_id                               = normal
|name                                    = Altered Collarbone
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 1
|tags                                    = currency, default
|metadata_id                             = Metadata/Items/Currency/AbyssalBenchTicketBreach
|stack_size                              = 20
|description                             = Desecrates a Rare Amulet, Ring or Belt with a
chance for otherworldly modifiers
|help_text                               = Right click this item then left click a Rare item to apply it.
|stack_size_currency_tab                 = 5000
|is_drop_restricted                      = true
|drop_text                               = Can be obtained from the Genesis Tree using a Lavish Wombgift while Curse of the Abyss is allocated.
}}

Altered Collarbone is a currency item.

## Mechanics
The Otherworldly mod pool is added to the normal desecrated mod pool when revealing. You are guaranteed to see at least one mod from the combined pool when revealing the unrevealed Desecrated mod, but it may be a normal Desecrated mod and not always an Otherworldly mod.

It is currently unknown whether the Otherworldly mods have equal weight or not. It is known that normal Desecrated mods do not have equal weight.

Altered Collarbone is incompatible with any omen that guarantees a specific lich's modifier (Omen of the Blackblooded, Omen of the Liege, or Omen of the Sovereign) and will cause an error message to occur.

### List of Overworldly modifiers
{{Modifier table
|q_tables=mod_stats, mod_spawn_weights
|q_join=mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where= mod_spawn_weights.value > 0 AND mods.domain = 28 AND mod_spawn_weights.tag = "breach_desecration"
|stat_text=1
|level=1
|spawn_weights=1
|q_orderBy = mods.name ASC, mods.id ASC
}}

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Breach}}
