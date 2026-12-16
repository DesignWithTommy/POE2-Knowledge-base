# Infuser
source: https://www.poe2wiki.net/wiki/Infuser
last_edit: 2026-10-12T12:40:53Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Fate of the Vaal

Infusers (or Vaal Infusers) are a type of currency that can be used to increase the quality of certain items beyond 20%, up to +10% = 30%, with a scaling chance of corrupting them item.

## Mechanics
Infusers add additional quality to an item, up to a maximum of +10% from Infusers. With no other modifiers to maximum quality, an item can reach 30% quality, potentially without Corrupting it. The bonus quality from Infusers is the same stat at the bonus quality found in Exceptional items; exceptional items also can only have their quality raised up to 30%.

Added quality from Infusers can stack with other sources of additional maximum quality; for example, an Essence of the Breach mod will increase an item's quality +20% to 40% then Infusers can further increase its quality +10% to 50%.

There are four types of Infusers, each of which is restricted to different classes of items. If an item has multiple quality stats (i.e. Grasping Mail), it will raise them all.

An Infuser use will always add at least +1% quality, with a chance to add +2% on high item level items (~1 in 6/16.7% at ilvl 82).

Each time an Infuser is used it will always add quality, then has a scaling chance to make the item corrupted that increases with with starting quality. Only the Corrupted tag is added to the item, nothing else, there is no modifying the item unpredictably as with most Corruption effects like Vaal Orbs.

An Infuser will never corrupt an item when used on an item with +0% bonus quality, providing one safe use of an Infuser on any compatible 20% quality item, resulting in an uncorrupted item with 21% to 22% quality (if randomly getting +2%). Odds are approximately +5% cumulative chance to corrupt per additional point of starting above 1%; from ~5% when used at 21% quality, scaling up to ~45% chance to corrupt when used at 29% quality.

## List of infusers
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Vaal%Infuser"
|large=1
|stack_size=1
|description=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* There are now 4 types of Infusers, existing Vaal Infusers are now Vaal Armourer's Infusers, which can be applied to Armour.
* All Infusers can only be used on items at or above 20% Quality.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}

{{Navbox Fate of the Vaal}}
