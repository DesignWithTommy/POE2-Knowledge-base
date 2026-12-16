# Omen
source: https://www.poe2wiki.net/wiki/Omen
last_edit: 2026-12-11T13:03:54Z
categories: Currency items, Omens, Ritual

{{Keyword infobox|Omen}}
Omens are a type of currency items. Activating an omen will guarantee a specified outcome when its condition is met, such as a guaranteed crafting outcome or an effect on the player character. Once triggered, the omen is consumed. Most omens are obtained from Ritual encounters, but some omens come from other content.

To use an omen, right-click to activate it. While it remains in the player's inventory, the activated omen will be consumed when the relevant condition is met. It is possible to have multiple related omens active at a time (e.g. an Omen of Sinistral Annulment and an Omen of Greater Annulment can be used together to remove two prefix modifiers). However, activating an omen while another, non-related omen is active may deactivate the old one.

Only one non-crafting omen can be used per area instance. Crafting omens can be used multiple times per instance, and different omen effects can be stacked, though they will typically prevent the craft if one or more omens are invalid combinations.

## Ritual omens
### List of crafting Ritual omens
{{Drop enabled base item table
|where = items.class_id = "Omen" AND items.description LIKE "%your next%"
AND items.drop_text LIKE "%Ritual%"
AND items.name NOT LIKE "%Omen of Gambling%"
AND items.name NOT LIKE "%Omen of Bartering%"
AND items.name NOT LIKE "%Omen of Recombination%"
|large=1
|drop_level=1
|description=1
|orderby=items.drop_level, items.description
}}

### List of non-crafting Ritual omens
{{Drop enabled base item table
|where = items.class_id = "Omen" AND (items.description NOT LIKE "%your next%")
AND items.drop_text LIKE "%Ritual%"
OR items.name LIKE "%Omen of Gambling%"
OR items.name LIKE "%Omen of Bartering%"
OR items.name LIKE "%Omen of Recombination%"
|large=1
|drop_level=1
|description=1
}}

### Wildwood omens
Wildwood omens are exclusively obtained from Omen Altars found in Viridian Wildwood encounters.

{{Drop enabled base item table
|where = items.class_id = "Omen" AND (items.description NOT LIKE "%your next%")
AND items.drop_text LIKE "%Wildwood%"
|large=1
|drop_level=1
|description=1
}}

## Abyss omens
Abyss omens have a chance to drop from Rare Abyss monsters with an "Amanamu's Void", "Kurgal's Final Gasp", or "Ulaman's Legion" Abyssal mod. Specifically for Amanamu's Void, certain other conditions may apply.

{{Drop enabled base item table
|where = items.class_id = "Omen" AND items.drop_text LIKE "%Abyss%"
|large=1
|drop_level=1
|description=1
|drop_text =1
}}

## Sagas
Sagas can be found in Expedition encounters in the Atlas. They can modify the islands spawned by an Expedition Logbook.

{{Drop enabled base item table
|where = items.class_id = "Omen" AND items.name LIKE "%Saga%"
|large=1
|drop_level=1
|description=1
|drop_text =1
}}

## Drop-disabled omens
{{Drop disabled item table
|where = items.class_id = "Omen"
|large=1
|drop_level=1
|description=1
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Amanamu's Void Omens now only have a chance to drop, rather than being 100% chance. All Abyssal Omens now scale with quantity modifiers but have a lower base chance to drop.
* The following Ritual Omens are no longer obtainable: Omen of Chaotic Rarity, Omen of Chaotic Quantity, Omen of Chaotic Monsters, and Omen of Chaotic Effectiveness.
}}
{{Version history table row|0.5.0|
* Abyss Omens no longer drop in areas below level 65.
* Added 5 Expedition Omens used to modify areas uncovered by Expedition Logbooks.
}}
{{Version history table row|0.4.0|
* Omen of Homogenising Exaltation and the Omen of Homogenising Coronation have been disabled from dropping. Existing items are still functional.
}}
{{Version history table row|0.3.0|
* Added 15 new Omens.
* Omens can now stack, with a maximum stack size of 10.
* The following Omens can no longer be obtained: Omen of Greater Annulment, Omen of Dextral Alchemy, Omen of Sinistral Alchemy, Omen of Dextral Coronation, and Omen of Sinistral Coronation.
}}
{{Version history table row|0.2.1|
* Adjusted the appearance of all Omens, the same number of Omens appear but which omens they are has been adjusted heavily to have the rare, and more powerful ones appear more frequently. The rarest ones should appear six-times more frequently in the Ritual Tribute Window as an example.
* Fixed a bug where Omens in Titan Inventory Expansion did not work.
}}
{{Version history table row|0.2.0|
* Omens now always appear as Ritual Rewards in Map areas. There's also a small chance for an additional Omen to appear.
}}
{{Version history table row|0.1.1|
* Increased the chance for Omens to appear as Ritual Rewards.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Ritual}}

{{Sister|poewiki}}
