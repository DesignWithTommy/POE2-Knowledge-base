# Forgemaster's Bench
source: https://www.poe2wiki.net/wiki/Forgemaster%27s_Bench
last_edit: 2026-12-08T19:21:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with unconfirmed statements, Crafting, Game mechanics

A Forgemaster's Bench is a crafting bench that allows three items of the same base type to be destroyed, creating a new item with similar properties. This process is colloquially referred to as "3-to-1". 

__TOC__

## Acquisition
The Forgemaster's Bench is unlocked after completing the quest Treasures of Utzaal by handing in The Hammer of Kamasa to Oswald in Act 3. Doing so will unlock the bench in towns and hideouts. 

## Mechanics
### Input items
The three destroyed items must meet the following criteria:

* The items must be identified.
* The items must be of the same rarity.
** The equipment items cannot be normal rarity.
** The Waystones ignore this rule.
* The items must have the same base type.
** If {{c|unique|unique}}, must also have be of the same unique type/name
* The items cannot be corrupted or mirrored,
** Sanctified items can be reforged, however.
* Item variant interactions can vary, for example:
** Shrine Sceptres can only be reforged with other sceptres granting the same Purity skill
** Portent amulets can be reforged regardless of granted skill and will roll a new random skill with level dependent on the output ilvl
** Darkness enthroned can be reforged regardless of which item type the inputs gain socketed bonuses as but will always return an item that gains bonuses as if it was gloves{{confirm|reason=n=5}}
** Any 3 rolls of The Unborn Lich can be reforged to produce a new copy with unrevealed desecrated modifiers.
** Grip of Kulemak can be reforged, however this will produce the lowest possible tier of this item, with 0 desecrated modifiers.
* The items cannot be wider than 2 inventory spaces - this prevents the use of Tapestry Relic and Incense Relic.

### Output item
The new item will inherit the following properties:

* Rarity
* Base type (and variant)
* Item level of the lowest item level input

Modifiers, sockets, and quality are rerolled and will not be retained. Any socketed augments will be lost.

## Special reforge recipes
{| class="wikitable"
! Input items !! Output items !! Notes
|-
| 1x Lapis Amulet + 1x Jade Amulet + 1x Amber Amulet || 1x Pearlescent Amulet || Items must have the same rarity
|-
| 1x Ruby + 1x Emerald + 1x Sapphire || 1x Diamond || Items must have the same rarity
|-
| 1x Time-Lost Ruby + 1x Time-Lost Emerald + 1x Time-Lost Sapphire || 1x Time-Lost Diamond || Items must have the same rarity
|-
| 3x Waystone, all of same tier || 1x Waystone one tier higher, up to Tier 15 || Waystones can be any rarity
|-
| 3x Tablets, all of same type, at least {{c|magic|magic}} || 1x Tablet of the same type || New Tablet with rerolled affixes, number of uses is the sum of the input, max 10
|-
| 3x Liquid Emotions, all of same type || 1x Liquid Emotion 1 tier higher || Does not work with Ancient Liquid Emotions
|-
| 3x Lesser Essences, all of same type || 1x regular Essence of the same type || 
|-
| 3x regular Essences, all of same type || 1x Greater Essence of the same type || 
|-
| 3x Greater Essences, all of same type || 1x random Greater Essence || Result can be the same type.
|-
| 3x Perfect Essences, all of same type || 1x random Perfect Essence || Result can be the same type.
|-
| 3x Lesser Runes, all of same type || 1x regular Rune of that type || 
|-
| 3x regular Runes, all of same type || 1x Greater Rune of that type || 
|-
| 3x regular Soul Cores, all of same type || 1x random regular Soul Core || Results are weighted.
|-
| 3x Catalysts, all of same type || 1x random Catalyst || Results are weighted.
|-
| 3x Wombgifts, all of same type || 1x random Wombgift || 
|}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Reforging Bench has been renamed to the Forgemaster's Bench.
}}
{{Version history table row|0.5.0|
* Added a new Reforging Bench recipe for Diamonds and Time-Lost Diamonds.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Essences now upgrade to better tier instead of random. {{undocumented}}
}}
{{Version history table row|0.2.0f|
* Attribute Runes now have a more appropriate gold value to vendors, and can be reforged into their higher tiers.
}}
{{Version history table row|0.2.0|
* The Reforging Benches in towns have been repositioned to more optimal locations. The Stash and Guild Stashes have also been slightly spaced apart to reduce misclicking.
* Runes now have 3 tiers, for example the Storm Rune has been split into a Lesser Storm Rune, a Storm Rune and a Greater Storm Rune. You are able to reforge 3 Lesser Runes for 1 regular Rune of that type, and reforge 3 regular Runes for 1 Greater Rune of that type.
* You can no longer reforge 3 Runes to obtain a random Rune in return.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Soul Cores of Atmohua, Zantipi, or Cholotl could not be used for the 3:1 recipe.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}
