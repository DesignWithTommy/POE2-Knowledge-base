# Essence of the Abyss
source: https://www.poe2wiki.net/wiki/Essence_of_the_Abyss
last_edit: 2026-09-29T08:41:12Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Abyss, Articles describing bugs, Base items, Essences, Pages with broken skill links

{{Item
|rarity_id                               = normal
|name                                    = Essence of the Abyss
|class_id                                = StackableCurrency
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 1
|tags                                    = essence, currency, default
|metadata_id                             = Metadata/Items/Currency/CurrencyCorruptedEssenceAbyss
|stack_size                              = 10
|description                             = Removes a random modifier and augments a Rare item with a new guaranteed modifier
Equipment: Mark of the Abyssal Lord
|help_text                               = Right click this item then left click a Rare item to apply it.
|stack_size_currency_tab                 = 5000
|essence_monster_modifier_ids            = MonsterEssenceAbyss
|drop_text                               = Can sometimes be found from monsters frozen in essences near abysses.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}
{{keyword infobox|MarkofAbyssalLord}}
Essence of the Abyss is an essence.

## Mechanics
Using this essence adds the modifier Bears the Mark of the Abyssal Lord, which can either be a prefix ("Abyssal") or a suffix ("of the Abyss"). The weighting appears to be equal regardless of whether a prefix or suffix was removed, unless if a prefix or suffix is blocked from being added by this essence. This modifier is considered mutually exclusive with a desecrated modifier; it is not possible to add this affix to an item that already has a desecrated modifier.

When using a preserved bone to Desecrate the item, it will always attempt to remove this modifier first, replacing it with an unrevealed Desecrated modifier "of a higher tier". It appears to cull modifier options that have a level of less than 40% of the item's item level (e.g. an item level 80 item will not reveal into mods less than level 32). This effect is subject to minimum modifier level mechanics.

Minimum Modifier Level: The modifier options when the desecrated modifier is revealed are at least this level or higher, except if a specific modifier type would be excluded entirely from being able to roll.
* In other words, at least one tier of each mod will always be eligible to roll, respecting item level. For example, if all tiers of a type of a modifier would be excluded, and the highest modifier tier is below Level 32 (e.g. Light Radius), the highest tier of Light Radius (requiring Level 30) would still be able to roll.

It does not appear to bias modifier weights towards higher tier modifiers, nor does it appear to be influenced by the modifier that was replaced.

If the Mark of the Abyssal Lord modifier is fractured, another modifier will be replaced instead when using a preserved bone.

Using a Vaal Orb on an Essence monster containing an Essence of the Abyss will remove Essence of the Abyss if the result is an upgrade or reroll to another type.{{bug}}

### "Failed to Apply Item" error
Due to the fact that Essence of the Abyss can add either a prefix or a suffix (unlike the vast majority of essence-like effects) and that it chooses which to add at use time, a "Failed to apply item: Item cannot apply to the target item." error may be received when using affix-restricting effects like Omen of Sinistral Crystallisation or Omen of Dextral Crystallisation on items with full affixes. For example, the Essence of the Abyss chooses to add a prefix on an item with full prefixes but your Omen of Dextral Crystallisation is forcing a suffix to be removed, meaning there is no open prefix slot and resulting in the Essence not being used and an error being output.

When this error occurs, simply use the Essence of the Abyss again (optionally holding shift to speed things up) until it chooses the side with an open affix slot and using the Essence with the Omen succeeds.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
* (Unknown hotfix) Replacing Mark of the Abyssal Lord with a desecrated modifier no longer guarantees the highest possible tier modifiers. {{Undocumented}}
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Abyss}}
