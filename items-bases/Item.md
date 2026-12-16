# Item
source: https://www.poe2wiki.net/wiki/Item
last_edit: 2026-09-20T21:33:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Items

Items are ingame objects that can be picked up and placed into the character's Inventory. Examples of items include equipment, currency, flasks, jewels, skill gems, waystones, relics, and socketables.

## Rarity
Rarity is a category descriptor of an item's structural state within the item-generation and crafting process. For non-unique items, rarity determines how many affixes an item may have and how those affixes are grouped and constrained. For both non-unique and unique items, rarity also determines which crafting actions can be applied to them, with the exception of items that are unmodifiable by design or sanctified. 

For modifiable items, rarity works under the following rules:

{| class="wikitable" style="text-align:left;"
|-
! Rarity !! Description !! Identification !! Disenchant Output
|-
! {{c|normal|Normal}}
| 
* Have no affixes (prefixes and/or suffixes).
* Can be upgraded to magic, rare, or unique with basic currency, special currency, and/or crafting benches from league mechanics.
| Drop identified naturally.
| N/A
|-
! {{c|magic|Magic}}
| 
* Have 1-2 affixes (prefixes and/or suffixes) naturally. 
* Affixes can be increased/reduced above/below 1-2 affixes via basic currency, special currency, and/or crafting benches from league mechanics. Increasing the affixes above 2 will upgrade the item's rarity to rare while reducing the affixes below 1 will retain the item's magic rarity.
* Items such as non-unique relics and flasks cannot be upgraded to rare as they are capped at 2 modifiers.
| rowspan="3" | Drop unidentified naturally. Exceptions include items acquired while affected by certain unique effects, strongbox modifiers, expedition remnant modifiers, or corruption.
| Transmutation Shard
|-
! {{c|rare|Rare}}
| 
* Have 3+ affixes (prefixes and/or suffixes) naturally, up to 4 or 6 depending on item type.
* Affixes can be increased/reduced above/below 3-6 affixes via basic currency, special currency, and/or crafting benches from league mechanics. Reducing the affixes below 3 will retain the item's rare rarity.
* Can be sanctified with an Omen of Sanctification and a Divine Orb.
| Regal Shard 
(2 if it has 6+ affixes)
|-
! {{c|unique|Unique}}
| 
* Usually inherit the implicit modifiers of their base item if one exists.
* Can have 1+ unique affixes, including exclusive affixes that are not otherwise available in the modifier pool for that given item basetype.
* Can have variable modifiers out of a set list that are generated when the item drops.
* Cannot have modifiers added or removed via basic currency, with the exception of corrupted vaal uniques which can have some affixes replaced with a Vaal Cultivation Orb.
| Chance Shard
|}

## Quality
{{main|Quality}}

Quality is a stat that either improves existing or adds new modifiers to an item. It can be applied to equipment (except quivers, jewels, and belts) and skill gems. Most items which can have quality have a default maximum of 20% quality, though items can rarely drop with over 20% quality and items can have their maximum quality raised via certain methods. Effects which grant a global increase to gem quality apply independently of this maximum. 

Quality is a unique multiplier to the related stat that is applied after all other modifiers, including corruption/sanctification magnitude modifiers, and rounding. Values are truncated after the quality multiplier is applied.

{| class="wikitable"
|-
! Item type !! Currency !! Effect per % quality
|-
| Martial weapons 
| style="text-align:center;" | Blacksmith's Whetstone 
| 1% more local Physical Damage
|-
| Wands, Sceptres, and Staves 
| style="text-align:center;" | Arcanist's Etcher 
| +1% to inherent skill quality{{efn|name=Skill quality}}
|-
| Armour (equipment) 
| style="text-align:center;" | Armourer's Scrap 
| 1% more local Defence
|-
| Amulets and Rings 
| style="text-align:center;" | Catalyst 
| 1% increased modifier magnitude
Modifier tag varies by catalyst
|-
| Flasks 
| style="text-align:center;" | Glassblower's Bauble 
| 1% more local Life/Mana Recovery
|-
| Charms
| style="text-align:center;" | N/A (as dropped)*
| 1% increased local Duration
|-
| Skill gems 
| style="text-align:center;" | Gemcutter's Prism 
| Varies by skill, either adding a new skill modifier or enhancing an existing one
|}
 *: Charm quality cannot be manually increased, though they can drop with quality and can have their quality modified through corruption. 

## Item level
Many types of item have an item level. For modifiable items, this determines which affixes and tiers can roll on them.

Items dropped from chests and other non-monster sources will equal the area level. Items from monsters will usually drop at a drop level equal to the monster level, which itself usually is equal to the area level. However, drop level can be increased in certain ways:

* Items dropped by {{c|rare|rare}} monsters have +1 to item level
* Items dropped by {{c|unique|unique}} monsters have +2 to item level
* Maps that are Irradiated grant +1 monster level to all monsters in the area
* Maps with Coalesced Corruption or cleansed maps can have a modifier that grant +1 monster level to all monsters in the area

### Drop level
Most items have a drop level, which indicates the minimum area level or monster level required for an item to be eligible to drop. Stronger base types generally have a higher drop level. For equipment, the drop level usually matches the base item's required level, though there are some exceptions.

## Corrupted
{{main|Corrupted}}
Corrupted items cannot be altered further through regular crafting methods. The process of making something corrupted is referred to as corruption, which cannot be reversed and have wildly varying results.

Corrupted items cannot be further modified except with certain crafting methods, namely the special crafting benches/currencies found in Atziri's Temple. Some of these options cause the item to become Twice Corrupted, preventing them from being modified again.

## Sanctified
{{main|Sanctified}}
Sanctified items represent an item that has been modified with an Omen of Sanctification. Sanctified items cannot be modified by most crafting methods. They act as a way to multiply modifier values for non-unique items.

## Mirrored
{{main|Mirrored}}
Mirrored items represent copies of an original and cannot be modified by most crafting methods. Mirrored items can be created by using a Mirror of Kalandra on a non-mirrored item.

## Desecrated
{{main|Desecrated modifier}}
Desecrated items are items that have either a revealed or unrevealed desecrated modifier. They are generally obtained from Abyss-related mechanics or from crafting items using preserved bone currency. Unrevealed desecrated items can be revealed at the Well of Souls.

## Exceptional
High Tier Rare items with least item level 78 can rarely drop as a {{c|normal|Normal}} Exceptional base with over 20% quality (max 30%) or an additional augment socket. The item base will be prefixed as "{{c|normal|Exceptional}}" until it is identified.

The extra augment socket from Exceptional bases can stack with the one that can be gained via corruption.

Exceptional items cannot drop in maps until specific Atlas passive skills have been be allocated. Exceptional items can drop in Ascension trials at above a certain area level.

Infusers can raise an exceptional item's quality up to 30% (+10%), as the bonus quality on exceptional items is the same stat as added quality from infusers.

## Quest
Quest items are green-labeled objects that are obtained as part of a campaign or endgame questline and are designed either to be turned in to an NPC or consumed for a permanent reward. They do not follow the rarity system and are excluded from standard item-generation and crafting rules.

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Some items and content now require you to specialise in them through Atlas Passive Skills including Exceptional Items, Fracturing Orb, Irradiated Tablet and Overseer Tablet.
}}
{{Version history table row|0.3.0|
* Modifier ranges on items now show a positive sign if the modifier range spans both negative and positive values.
}}
{{Version history table row|0.1.1|
* Reduced the chance for items to roll some of the less-desirable item modifiers.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Notes
{{Notelist|notes=
{{efn|name=Skill quality|As of version 0.2.0, inherent skills found on wands, sceptres, and staves now gain an equivalent amount of quality as the weapon itself. This is correctly reflected in the Skills Panel, but is currently not reflected in the gem's hover tooltip.{{bug}} Global quality effects apply to Wand/Sceptres/Staves and are reflected in both gem's hover tooltip as well as Skills Panel.}}
}}

{{Navbox Items}}

{{Sister|poewiki}}
