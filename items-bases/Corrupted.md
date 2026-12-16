# Corrupted
source: https://www.poe2wiki.net/wiki/Corrupted
last_edit: 2026-12-10T17:00:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Articles with unconfirmed statements, Item mechanics

{{about|item corruption|other uses|Corruption}}
{{Keyword infobox|Corrupted}}

Corrupted is a special modifier and item tag. The process of making something corrupted is referred to as corruption.

__TOC__

## Mechanics
Items and craftable objects with the {{c|corrupted|Corrupted}} tag cannot be altered further through regular crafting methods, and cannot be reversed. 

Socketable items such as runes, soul cores, and talismans that do not add enchantments (eg. via Socket-bound items) can still be placed into or replaced in a corrupted item's sockets, and corrupted skill gems can have their base gem level increased with Uncut Gems which carries over when the gem is levelled up.

## Sources of corrupted items
* Using a Vaal Orb on items, strongboxes, or other eligible objects will cause them to become corrupted and may also result in one of several unpredictable outcomes, dependent on base type or item class and item level.
** In Jiquani's Sanctum in Act 3, there's a Corruption Altar ("Paquate's Mechanism") that lets you apply a Vaal Orb effect on an item, once per character.
* Some items, including Prospero's Coins and certain unique items like Prism of Belief, are only obtainable as corrupted items.
* Corrupted strongboxes contain corrupted items.
* Certain crafting benches/currencies from Atziri's Temple (Infusers, Ancient Infuser) can corrupt items.

## Modifying corrupted items
Corrupted items cannot be modified except with certain items from Atziri's Temple, which can provide currencies or crafting benches that can be used on corrupted items specifically. Some of these crafting options makes the item {{c|corrupted|Twice Corrupted}}, preventing them from being corrupted any further.

{| class="wikitable"
|-
! Crafting Bench !! Itemized !! Room !! Effect !! Notes
|-
| Corruption Instiller || Architect's Orb || Locus of Corruption || Modifies a Corrupted Equipment or Jewel item unpredictably or destroys it || 50% chance to add a second corrupted enchantment; item is destroyed on failure
|-
| Morphology Mechanism || Vaal Cultivation Orb || Apex of Oblation || Replaces up to 2 modifiers on a Corrupted Vaal Unique or Replaces other Uniques with a Corrupted Unique of the same Item Class || Has a chance to transform modifiers to its Cultivated unique item modifier on valid items
|-
| Gem Corrupter || Crystallised Corruption || Thaumaturge's Cathedral || Modifies a Corrupted Skill Gem unpredictably or destroys it || 50% chance to add a second gem corruption outcome; gem is destroyed on failure
|}

These can be obtained from defeating Atziri, the Red Queen:
* Vaal Siphoner: Can be used on Corrupted rare jewellery. After killing enough monsters while having the item equipped, a random explicit modifier is downgraded by one tier (if possible) and all other modifiers have their values rerolled between their current modifier range and 110%.
* Orb of Sacrifice: Removes a random explicit mod to upgrade a corrupted enchantment. Each Orb of Sacrifice can only be used on specific item types.

## Corruption enchantment modifiers
{{main|List of item corruption enchantment modifiers}}

Corruption enchantments or Vaal enchantments are special enchantment modifiers from a pool dependent on the item's item class and item level. They are displayed separately from other {{c|enchanted|enchantments}}. They do not replace existing enchantments. Similarly, adding enchantments such as by socketing runes or soul cores will not replace existing corruption enchantments.

There are various Orbs of Sacrifice that can be used on specific types of Rare items to replace a corruption enchantment with an exclusive upgraded version at the cost of removing a random explicit modifier.

## Corruption outcomes
When an item is corrupted by a source that explicitly "modifies [the item] unpredictably", or drops corrupted, one of the following outcomes will apply at random. The odds of each effect seem to be all equally likely, but the specific effect within each outcome may use a weight system dependent on item level and item class/base type. The exception are Architect's Orb and its corresponding device in Atziri's Temple, which guarantee adding a corruption enchantment when they apply a corruption outcome.

Certain soul cores and the drop-disabled item Omen of Corruption removes the "No change" outcome, increasing the remaining outcomes' relative odds. It does not remove the "pseudo" no change outcome for items that lack item sockets, or for outcomes like quality change that can roll a change of 0.

### Non-unique equipment
* No change.
* Reroll up to three modifiers into new modifiers.
* Adds a special Vaal enchantment to the item.
* Adds an item socket to weapons (including sceptres) and armour, ignoring socket limits.
** For jewellery, no change. (This outcome is unaffected by Corrupting will always result in change.){{confirm}}
** The item cannot have more sockets than the amount of space the item takes up.
** If the item is socketed with Cadigan's Epiphany or Bejeweled, the item cannot gain an augment socket via corruption.

### Unique equipment
* No change.
* Applies a modifier magnitude multiplier of 0.78x to 1.22x (in 0.01 increments) before rounding to explicit modifiers. Applies before quality effects.
** The resulting values are rounded to the nearest whole number, rather than always being rounded down like most decimal values in the game. However, testing suggests the game may use truncation with a +0.5 shift instead of standard rounding. This appears to bias internally negative stats (like 10% Reduced Dexterity) toward zero, preventing some expected values from appearing while making others more common. A formula of trunc(value + 0.5) may explain this behavior. 
* Adds a special Vaal enchantment to the item.
* Adds an item socket to weapons (including sceptres) and armour, ignoring socket limits.
** For jewellery, no change. (This outcome is unaffected by Corrupting will always result in change.){{confirm}}
** The item cannot have more sockets than the amount of space the item takes up.
** If the item is socketed with Cadigan's Epiphany or Bejeweled, the item cannot gain an augment socket via corruption.
Note: Mageblood can reroll it's Mage's Legacies.

### Gems
* No change.
* Permanently add or subtract one gem level. This is retained when upgrading the gem level using an uncut gem. Max level gems can exceed their normal maximum this way, but cannot go below Level 1.
* Add or remove a socket.
* ±10% to Quality, up to 23%.

### Flasks and charms
* ±10% to Quality, up to 23%.

### Non-unique jewels
* No change.
* Reroll up to three explicit modifiers.
* Adds a special Vaal enchantment to the item.
* Adds or removes an explicit modifier. This outcome ignores the normal limit of 2 prefixes and 2 suffixes for rare jewels. This upgrades a normal or magic jewel's rarity if they are already at their affix limit.
** If used on a 5-mod jewel, the added affix can be a prefix or suffix, regardless of if the jewel had 3 prefixes or suffixes.

### Unique jewels
* No change.
* Adds a special Vaal enchantment to the item.
* Applies a modifier magnitude multiplier of 0.78x to 1.22x (in 0.01 increments) before rounding to explicit modifiers. Applies before quality effects.
* No change. (This outcome is unaffected by Corrupting will always result in change.){{confirm}}

### Waystones
* No change.
* Increase or lower the Waystone's Tier by 1, randomizing its modifiers.
** Note: this is the primary way to obtain a Waystone (Tier 16), by corrupting a Waystone (Tier 15).
* Prevent prefixes from being removed, then reforge the item, removing all suffixes and adding the same number of prefix modifiers, ignoring modifier limit (or vice versa with suffix lock/prefix reforge).
* Prevent prefixes and suffixes from being removed, then reforge the item, adding between 0 and 4 random number of additional modifiers, having up to 8 modifiers.

### Essence imprisoned monsters
* No change.
* Essence monsters are freed immediately
* Add an additional random essence
* Reroll all essences, transforming them into the same tier of essences
* Upgrade an essences to their next tier, or upgrade perfect essences into a random Corrupted Essence.

### Tablets
Tablets can be corrupted using an Ancient Infuser only.

* Add a random tablet modifier, bypassing its default modifier limit.
* Add up to 10 additional uses.
* Transform the tablet into a random type of tablet, rerolling all of its modifiers.
* Destroy the tablet.

### Strongboxes
Using a Vaal Orb on a strongbox will corrupt all items that drop from the strongbox, if possible. Corruption will not change the affixes on the strongbox.

### Special outcomes/interactions
#### Glimpse of Chaos
Glimpse of Chaos has unique corruption outcomes:

* Remove one random unique explicit modifier from this item.
** This item can no longer be modified if it removes the Can be modified while Corrupted modifier.
* Add a special Vaal enchantment to the item.
** Special Vaal enchantments do not replace each other; each time a unique outcome is rolled, it simply adds it to the item. There is no limit other than the pool of modifiers.
* Transform into a random unique helmet, retaining any special enchantments it had, up to a maximum of 2.
* Transform into a random {{c|rare|rare}} helmet with a random base type, retaining any special enchantments it had, up to a maximum of 2.

#### Guiding Palm/Palm of the Dreamer
Palm of the Dreamer can only extremely rarely obtained by corrupting Guiding Palm uniques: Guiding Palm of the Heart, Guiding Palm of the Eye, or Guiding Palm of the Mind.

#### Headhunter
When corrupted, Headhunter can gain an exclusive corrupted enchantment that converts a specific gained monster modifier into a different one.

#### Strugglescream
Strugglescream has a chance to turn into a {{c|rare|Rare}} amulet when corrupted, gaining random explicit modifiers while keeping any enchantments that were already on it.

## List of inherently corrupted unique items
{{Drop enabled unique item table
|where=items.is_corrupted = true
|large=1
|base_item=1
|level=1
|stat=1
}}

## Version history
Prior to version 0.2.0g, one corruption outcome for both unique and non-unique sceptres, wands, and staves was one that grants ±10% to caster weapon Quality, up to 23%.

{{Version history table header}}
{{Version history table row|0.5.4|
* The following Augments can no longer be socketed into Augment Sockets on Corrupted or Sanctified items, as those items would not be able to be modified: Astrid's Creativity, Katla's Gloom, Kolr's Hunt, Medved's Tending, Raven-Touched Shard, Serle's Triumph, Thrud's Might, Uhtred's Sidereus, and Vorana's Carnage.
}}
{{Version history table row|0.5.0|
* The Corruption outcome that randomises the numeric values of the modifiers on an item beyond the normal range now multiplies each modifier based on the current value, instead of randomising the value.
}}
{{Version history table row|0.3.0|
* Unidentified Corrupted Waystones can now be used to access a Corrupted Nexus.
* Waystones can no longer have greater than 8 modifiers when Corrupted.
* Jewels and Time-Lost Jewels can no longer roll Minion Accuracy modifiers.
* The Weapon Swap Speed Jewel and Corruption modifiers can no longer roll.
}}
{{Version history table row|0.2.0g|
* Sceptres, Wands, and Staves can now correctly roll an additional Rune Socket as a Corruption outcome.
** This replaced the outcome that grants ±10% to caster weapon Quality, up to 23%, which also affected the quality of granted skills.{{Undocumented}}
}}
{{Version history table row|0.2.0|
* Using a Vaal Orb on an item can no longer cause a modifier with a value of 1 to be reduced to 0.
* The Corruption modifiers on Jewels that provide +5-10 of a specific attribute now have values of +4-6.
* The Corrupted modifier on Helmets and Rings that provides 1-2% of Life Regenerated per Second can no longer roll. It has been replaced with a new Corrupted modifier that provides 1-2% increased Life Regeneration Rate.
* The "Debuffs you inflict have 20-30% increased magnitude of Slows" Corrupted modifier on Gloves can no longer roll.
}}
{{Version history table row|0.1.0f|
* (Hotfix 3) Fixed a bug where the Corrupted Skill Gem Level Modifier wasn't applying.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Sanctified

## References
{{reflist|refs=
}}

{{Sister|poewiki}}
