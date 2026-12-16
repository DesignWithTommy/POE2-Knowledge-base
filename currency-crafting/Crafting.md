# Crafting
source: https://www.poe2wiki.net/wiki/Crafting
last_edit: 2026-12-08T19:19:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Crafting, Game mechanics

Crafting is a mechanic in Path of Exile 2 that involves using currency or certain game mechanics to modify the inherit stats and modifiers of items. Almost all items can be "crafted" to change and enhance the item- the current exceptions being corrupted and mirrored items, which because of their status as "corrupted" or "mirrored" cannot have normal crafting currencies or processes done upon them (Note: it is still possible to add runes and soul cores to their rune sockets).

__TOC__

## Mechanics
The process of crafting is the addition or augmentation of modifiers (or the rerolling of the value of those modifiers- see {{section link||Randomising numerical values}}) onto an item through various chance-based or deterministic steps. Certain currencies and crafting items can alter the odds for a specific outcome to occur.

### Upgrading rarity
"Upgrading" refers to changing an item's rarity.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Orb of Transmutation || Only usable on {{c|normal|normal}} items || Upgrades an item from {{c|normal|normal}} to {{c|magic|magic}}, adding 1 modifier
|-
| Orb of Alchemy || Only usable on {{c|normal|normal}} or {{c|magic|magic}} items. Cannot be used on flasks/charms/relics || Upgrades an item to {{c|rare|rare}}, adding 4 modifiers
|-
| Orb of Chance || Only usable on {{c|normal|normal}} items || Either upgrades an item from {{c|normal|normal}} to {{c|unique|unique}} or destroys it
|-
| Regal Orb || Only usable on {{c|magic|magic}} items || Upgrades an item from {{c|magic|magic}} to {{c|rare|rare}}, adding 1 modifier
|-
| Lesser/regular/Greater Essences || Only usable on {{c|magic|magic}} items || Upgrades an item from {{c|magic|magic}} to {{c|rare|rare}}, adding one guaranteed crafted modifier
|-
| Vaal Orb  ||         || Corrupts an item; has a chance to upgrade waystones into rare
|}

Other methods to involving upgrading an item's rarity include:

* Omens:
** Omen of the Ancients causes the next used Orb of Chance to always transform the item into a unique, but the resulting unique can be anything from the same item type.
** Drop-disabled:
*** Omen of Sinistral Alchemy causes the next used Orb of Alchemy to add the maximum number of prefix modifiers.
*** Omen of Dextral Alchemy causes the next used Orb of Alchemy to add the maximum number of suffix modifiers.
*** Omen of Sinistral Coronation causes the next used Regal Orb to add a prefix modifier.
*** Omen of Dextral Coronation causes the next used Regal Orb to add a suffix modifier.

### Augmenting and removing modifiers
"Augmenting" refers to adding an explicit modifier to an item without changing its rarity. Magic items (this includes almost all flasks, charms, and relics) have a default modifier limit of 2 (1 prefix and 1 suffix) , while almost all rare items have a default modifier limit of 6 (3 prefixes and 3 suffixes)- the exception being rare jewels, which have a limit of 4 (2 prefixes and 2 suffixes).

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Orb of Augmentation || Only usable on {{c|magic|magic}} items || Adds an explicit modifier to a {{c|magic|magic}} item, up to its modifier limit
|-
| Exalted Orb  || Only usable on {{c|rare|rare}} items || Adds an explicit modifier to a {{c|rare|rare}} item, up to its modifier limit
|-
| Orb of Annulment  || Only usable on {{c|magic|magic}} or {{c|rare|rare}} items || Removes an explicit modifier from a {{c|magic|magic}} or {{c|rare|rare}} item without affecting rarity
|-
| Chaos Orb  || Only usable on {{c|rare|rare}} items || Removes an explicit modifier from a {{c|magic|magic}} or {{c|rare|rare}} item without affecting rarity, then adds an explicit modifier.
|-
| Vaal Orb  ||         || Corrupts an item; has a chance to reroll up to 3 random modifiers on equipment and jewels; has a chance to add or remove an extra explicit modifier on jewels, bypassing modifier limits
|-
| Perfect/Corrupted Essences, Alloys, Liquid Emotions || Only usable on {{c|rare|rare}} items || Removes an explicit modifier from a {{c|rare|rare}} item without affecting rarity, then adds an guaranteed crafted modifier
|-
| Preserved bones || Only usable on {{c|rare|rare}} items || Adds a desecrated modifier to an item
|-
| Blazing Flux, Chilling Flux, Crackling Flux, Void Flux ||          || Replaces all explicit resistance modifiers on an item to a specific type
|-
| Orb of Sacrifice || Only usable on equipment with a Vaal enchantment || Removes a random explicit modifier on the item and replace one of its Vaal enchantment modifier with its upgraded version.
|}

Other methods to augment or remove modifiers on items include:

* Omens:
** Omen of Greater Exaltation causes the next used Exalted Orb to add two modifiers.
** Omen of Sinistral Exaltation causes the next used Exalted Orb to add a prefix modifier.
** Omen of Dextral Exaltation causes the next used Exalted Orb to add a suffix modifier.
** Omen of Sinistral Annulment causes the next used Orb of Annulment to remove a prefix modifier.
** Omen of Dextral Annulment causes the next used Orb of Annulment to remove a suffix modifier.
** Omen of Sinistral Erasure causes the next used Chaos Orb to remove a prefix modifier.
** Omen of Dextral Erasure causes the next used Chaos Orb to remove a suffix modifier.
** Omen of Whittling causes the next used Chaos Orb to remove the lowest level modifier.
** Omen of Sinistral Necromancy causes the next preserved bone to add a desecrated prefix modifier.
** Omen of Dextral Necromancy causes the next preserved bone to add a desecrated suffix modifier.
** Omen of Light causes the next used Orb of Annulment to remove the item's desecrated modifier.
** (Drop-disabled) Omen of Greater Annulment causes the next used Orb of Annulment to remove two modifiers.

### Randomising numerical values
Certain currencies can adjust the numerical values of stats found on items within a designated range without reforging or changing their current modifiers.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Divine Orb  ||         || Randomises the values of implicit and explicit modifiers
|-
| Vaal Orb  ||         || Corrupts an item; has a chance to apply a 1.22-0.78x explicit modifier magnitude multiplier (rounded up)
|-
| Vaal Siphoner || Can only be used on {{c|corrupted|Corrupted}} {{c|rare|Rare}} amulets or rings || Item will store monster kills once applied; after killing enough monsters, a random modifier's tier is downgraded by one, then modifier values will be rerolled with a range of its current value and 110% of maximum
|}

Other methods to reroll numerical values on items include:
* Omens:
** Omen of the Blessed causes the next used Divine Orb to reroll only the item's implicit modifier.
** Omen of Sanctification causes the next used Divine Orb on a {{c|rare|Rare}} item to turn it Sanctified, applying a 1.22-0.78x explicit modifier magnitude multiplier (rounded up)

### Modifying quality
Quality affects certain inherent stats of an item. The amount of quality gained on using quality currency depends on the item level of the item or if the item is unique.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Armourer's Scrap || Only usable on armours || Improves quality of an armour, causing it to have more base defences.
|-
| Vaal Armourer's Infuser || Only usable on armours || Improves quality of an armour, causing it to have more base defences, with a chance to corrupt the item each use. Can add up to 10% additional quality.
|-
| Blacksmith's Whetstone || Only usable on martial weapons || Improves quality of a martial weapon, causing it to have more base physical damage.
|-
| Vaal Blacksmith's Infuser || Only usable on martial weapons || Improves quality of a martial weapon, causing it to have more base physical damage, with a chance to corrupt the item each use. Can add up to 10% additional quality.
|-
| Arcanist's Etcher || Only usable on wands, sceptres, and staves || Improves quality of a caster weapon.
|-
| Vaal Arcanist's Infuser || Only usable on wands, sceptres, and staves || Improves quality of a caster weapon, with a chance to corrupt the item each use. Can add up to 10% additional quality.
|-
| Glassblower's Bauble || Only usable on flasks || Improves quality of a flask, causing it to recover more mana or life per second.
|-
| Gemcutter's Prism || Only usable on gems || Improves quality of a gem.
|-
| Catalysts || Only usable on rings or amulets || Improves quality of rings and amulets and adds a quality type, enhancing the magnitude of modifiers with certain modifier tags. The default maximum is 20%.
|-
| Vaal Catalysing Infuser || Only usable on rings or amulets with at least 1% quality || Improves quality of rings and amulets, enhancing the magnitude of modifiers with certain modifier tags, with a chance to corrupt the item each use. Can add up to 10% additional quality.
|-
| Vaal Orb  ||         || Corrupts an item; has a chance to add or remove up to 10% quality from caster weapons, gems, flasks, and charms, up to a maximum of 23%
|}

Other methods of modifying quality include:
* Omens:
** Omen of Catalysing Exaltation causes the next Exalted Orb used to remove an amulet or ring's quality to increase the chance of adding an explicit modifier with the same type as the quality

### Modifying sockets
Skill gems can have up to 5 sockets for support gems or other skill gems in the case of meta gems.

Weapon and armour items have sockets which can be modified to socket runes or soul cores. Certain jewellery base types may also have a socket.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Lesser Jeweller's Orb || Only usable on skill gems or items with granted skills with 2 sockets || Adds a gem socket to a skill, causing it to have 3 sockets
|-
| Greater Jeweller's Orb || Only usable on skill gems or items with granted skills with 3 or less sockets || Adds a gem socket to a skill, causing it to have 4 sockets
|-
| Perfect Jeweller's Orb || Only usable on skill gems or items with granted skills with 4 or less sockets || Adds a gem socket to a skill, causing it to have the maximum 5 sockets
|-
| Artificer's Orb || Only usable on weapons and armour || Adds an item socket up to the item's maximum: 2 for two-handed weapons or body armours, 1 for one-handed weapons and other types of armour
|-
| Vaal Orb  ||         || Corrupts an item; has a chance to add or remove an item socket to armour and martial weapons, ignoring the socket limit
|}

Other methods of modifying sockets include:
* Cadigan's Epiphany: When socketed to an glove, destroys all augment sockets on the item to create a jewel socket. The item cannot be given augment sockets afterwards.

### Enchantments
Certain currencies can add an enchantment to an item which are separate from implicit or explicit modifiers.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Augments || Only usable on equipment with sockets || When inserted into an item socket, adds a specific enchantment modifier to the item. Augments can be overwritten by socketed a new augment to the socket.
|-
| Vaal Orb ||            || Corrupts an item; has a chance to add a special Vaal enchantment to equipment and jewels
|-
| Architect's Orb || Only usable on {{c|corrupted|Corrupted}} equipment || Has a chance to add a second Vaal enchantment to the item and turn the item {{c|corrupted|Twice Corrupted}}; item is destroyed on failure
|-
| Orb of Sacrifice || Only usable on equipment with a Vaal enchantment || Removes a random explicit modifier on the item and replace one of its Vaal enchantment modifier with its upgraded version.
|}

### Miscellaneous
The following currencies provide unique crafting effects.

{| class="wikitable"
! Currency !! Restrictions !! Effects
|-
| Vaal Orb ||            || For a full list of effects, see Corrupted
|-
| Fracturing Orb || Only usable on {{c|rare|rare}} items with at least 4 explicit modifiers || Fractures a random explicit modifier. Fractured mods cannot be removed, rerolled, or have its values changed.
|-
| Perfect Flux || Only usable on equipment with a Level 19 or less granted skill || Upgrades the level of granted skills on the item to 20
|-
| Crystallised Corruption || Only usable on {{c|corrupted|Corrupted}} skill gems || Has a chance to add a second corruption outcome and turn the skill gem {{c|corrupted|Twice Corrupted}}; item is destroyed on failure
|-
| Ancient Infuser || Only usable on tablets || Corrupts the tablet; see item page for possible results
|-
| Vaal Cultivation Orb || Only usable on {{c|corrupted|Corrupted}} unique equipment || Has a chance to replace up to two of the item's explicit modifiers with a cultivated modifier and turn the item {{c|corrupted|Twice Corrupted}}; item is destroyed on failure
|-
| Core Destabiliser || Only usable on soul cores || Modifies a soul core unpredictably; see item page for possible results
|-
| Orb of Extraction || Only usable on items with socketed augments || Destroys the item to extract non-socket-bound augments on the item
|-
| Mirror of Kalandra ||          || Creates a mirrored copy of an item with reflected artwork. The mirrored copy cannot be modified.
|}

Other miscellaneous crafting methods include:

* Omens:
** (Drop-disabled) Omen of Corruption causes the next used Vaal Orb to always result in change (remove the chance for no change to occur).

### Crafting benches and vendors
Crafting benches are interactable objects that provide a variety of different crafting options, and may offer exclusive effects or a greater degree of control with crafting.

* Salvage Bench - unlocked through Finding the Forge, converts armour or weapons with quality or rune sockets into their respective quality currency. Does not work on flasks, jewellery, or gems. Does not refund socketed currency.
* Forgemaster's Bench - destroys three items of the same base type, providing a similar item back. Can be used to upgrade or randomize certain items like Liquid Emotions (+1 tier), waystones (+1 tier), Essences (random), or Catalysts (random).
* Corruption Altar - found in Jiquani's Sanctum, functions identically to a Vaal Orb. Can only be used once per character.
* The Well of Souls - items can have their desecrated modifiers revealed at the Well, allowing the player to choose between three random outcomes.
* Atziri's Temple - certain level 3 rooms contain a crafting bench that provide special crafting options. These crafting benches can be itemized into currency.
* Verisium Anvil - unlocked via Farrow. Certain equipment can be runeforged to change its base item type to a Runeforged variant; armours gain Runic Ward, low-level unique weapons receive upgraded base stats, and Kalguuran uniques gain additional effects.

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
