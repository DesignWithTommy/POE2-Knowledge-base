# Waystone
source: https://www.poe2wiki.net/wiki/Waystone
last_edit: 2026-08-28T20:13:02Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Item classes, Maps

{{Keyword infobox|Waystone}}
Waystones are items that can be activated in the Map Device to access maps on the Atlas. 

__TOC__

## Crafting
Waystones are craftable items that can naturally have up to 6 modifiers (3 prefixes and 3 suffixes) and can be of normal, magic, and rare rarities. Once the waystone is used in the map device, the modifiers rolled on it are added to the map as area modifiers. Modifiers make maps more difficult and rewarding. The number of revives available for the opened map decreases with the number of explicit modifiers on the waystone, going from 6 with no mods down to 0 with 6+ explicit mods.

Omens such as Omen of Chaotic Rarity, Omen of Chaotic Quantity, and Omen of Chaotic Monsters can be used to alter waystones in ways that are not normally possible with basic currency. 

Waystones can also be corrupted. Corruption outcomes for waystones include:
*(25%) No change.
* (25%) Increase or lower the Waystone's Tier by 1, randomizing its modifiers.
** Note: this is the primary way to obtain a Waystone (Tier 16), by corrupting a Waystone (Tier 15).
*(25%) Prevent prefixes from being removed, then reforge the item, removing all suffixes and adding the same number of prefix modifiers, ignoring modifier limit (or vice versa with suffix lock/prefix reforge).
*(25%) Prevent prefixes and suffixes from being removed, then reforge the item, adding between 0 and 4 random number of additional modifiers, having up to 8 modifiers.

Combining 3 waystones of the same tier and rarity at the Reforging Bench will yield a waystone of a tier higher.

## Tiers
Waystones tiers vary from 1 to 16 and determine the area level of the map and consequentially the level of monsters and items found within. The natural area level for each waystone tier is shown below:

{{:List of waystones}}

## Related atlas passive skills
The following atlas passive skills are related to waystones:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND (passive_skill_stats.id LIKE "%Waystone%" OR passive_skill_stats.id LIKE "%map_drop%")
  AND passive_skills.id NOT LIKE "%AtlasGeneric%" AND passive_skills.id NOT LIKE "%AtlasBoss%"
  OR passive_skills.id = "AtlasGenericNotable25"
}}

## Waystone icons
The icons of waystones have changed across several versions, reflecting major changes to the endgame:

File:Waystone icons series 0.5.png|Version 0.5.0: Arbiter of Divinity series waystones. They now display distinct numerical tiers via cuneiform.
File:Waystone icons series 0.1.png|Version 0.1.0: Arbiter of Ash series waystones. They become more corrupted as their tiers increase.

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Waystones must now be identified in order to activate them in the Map Device.
* Adjusted the values of general Precursor Tablet Modfiiers to be similar to the same type bonuses granted by Waystone Modifiers. Also reduced the roll variance of these Modifiers.
* The following Modifiers can no longer roll on Waystones: Baron's, Beastly, Brambled, Doryani's, Enervating, Faridun's, Hallowed, of Nemeses, Perennial's, Rusted, and Sacrificial.
* Whether a Map Modifier is a Suffix or a Prefix has been adjusted so that generally Prefixes are Modifiers that affect a monster output towards the player, and Suffixes are Modifiers that affect the player or monster defences.
* The following Suffix Modifiers are now Prefixes: Of Destruction, of Fleeting, of Impact, of Penetration, of Puncturing, of Shattering, of Splitting, and of Venom.
* The following Prefix Modifiers are now Suffixes: Buffering, Enduring, Enfeebling, Eroding, Evasive, Flaming, Hexwarded, Shocking, Sleet, and Slowing.
* The of Overpowering Waystone Modifier no longer causes Monsters to have increased Freeze Buildup, Shock Chance, or inflict increased Flammability Magnitude. It now causes Monsters to have increased Elemental Ailment Application.
* Waystone Modifier bonuses have been updated. They now provide more Monster Effectiveness, Pack Size, Item Rarity, Monster Rarity, or Waystone Drop Chance, depending on the modifier. These Modifiers are multiplicative with other sources, such as those found on the Atlas Passive Tree.
* Modifiers to Pack Size now also provide a chance for an additional Rare Monster to appear in Rare Monster packs.
* Monster Rarity is a new stat available that affects the chances of magic and rare monsters, and the chance for additional modifiers on Rare Monsters.
* Map modifiers that included sources of increased number of Rare Monsters or increased number of magic Monsters have been updated to only display the number at the header of the map, and not also be displayed amongst the explicit modifiers. This is not a functional change.
}}
{{Version history table row|0.4.0|
* Waystones can no longer be instilled using Liquid Emotions.
}}
{{Version history table row|0.3.0|
* Modifiers on Waystones has been reworked. Now every Modifier comes with a downside (e.g. Monsters deal 20% of Damage as Extra Cold), a specific upside (e.g. +10% to Monster Pack Size) and some amount of additional Waystone Drop Chance.
* Downside Modifiers have been made weaker to account for the ability to have more present than before.
* Waystones can no longer have greater than 8 modifiers when Corrupted.
}}
{{Version history table row|0.2.0d|
* (Hotfix 1) At higher tiers of Maps, the amount of Waystone chance increase required to guarantee Map drops from Final Rares or Map Bosses is now lower. You now need less Waystone chance to ensure a Map drops from these conditions at Tier 12+ Maps, notably changing at Tier14+. This results in easier sustain at the top tiers of Endgame.
}}
{{Version history table row|0.2.0|
* How Waystones are obtained in Maps has been redesigned. Our intention is to make both sustaining waystone drops much more reliable and less dependant on random elements.
* Waystones can no longer drop at a lower tier than the map you are in.
* Waystones dropped by Final Map Bosses will now always be one tier higher than the map you are in.
* Final Map Bosses and the final naturally-occurring Rare Monsters in Tier 1 maps have a 100% chance to drop a waystone. This chance scales down as you get into higher Map Tiers, but will still be guaranteed with appropriate investment into Waystone Suffix Modifiers and through the Atlas Passive Tree. Natual waystone drops have been reduced to compensate.
* Removed chances for Waystones to drop a Tier higher from the Atlas Passive Tree, and lowered the amount of Waystone Quantity available on the Atlas Passive Tree.
* Sources of "Map Boss have a chance to drop a Waystone of the current tier or higher" have been replaced by "increased quantity of Waystones dropped by Map Bosses".
* Doryani now has up to 10 Waystones available to purchase, either at Tier 1, or one Tier below your highest-completed Tier.
* The Waystone chance granted by Waystone Suffix Modifiers has been reduced as a result of the new chances to drop Waystones.
* Unidentified Waystones now provide 30% increased Waystone drop chance, instead of 30% increased Quantity.
}}
{{Version history table row|0.1.1|
* The chance for Map Bosses to drop a Waystone of the current tier or higher has been reduced to account for the increase in total number of Map Bosses.
* Added dedicated 2D art for Waystones that are instilled with layers of Delirium.
}}
{{Version history table row|0.1.0e|
* The Waystone Modifier that adds Burning Ground to your Maps no longer increases in coverage or area with higher Tier Waystones.
}}
{{Version history table row|0.1.0c|
* Increased the values of all Prefix Modifiers that can roll on Waystones. We've also adjusted the chances of getting the more commonly powerful Modifiers such as increases to Rarity and Pack Size.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
{{Navbox Endgame}}
{{sister|poewiki=Map}}
