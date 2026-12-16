# Augment
source: https://www.poe2wiki.net/wiki/Augment
last_edit: 2026-09-16T00:50:35Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Augments, Item classes

{{distinguish|Orb of Augmentation}}

Augments (previously known as Socketables) are a category of several groups of items that can socketed into an augment socket on an equipment item, adding a variety of bonuses. Bonuses from augments appear as {{c|enchanted|enchantments}}.

__TOC__

## Mechanics
Augments can be placed in augment sockets to add an enchantment to the item. Augments typically grant offensive modifiers to martial weapons, caster-related modifiers to wands and staves, minion-related modifiers to sceptres, and defensive modifiers to armour, shields, and foci. Once socketed, augments cannot normally be removed, but can be replaced by another augment. Doing so will destroy the previous augment.

It is possible to remove an augment without destroying it using an Orb of Extraction (or its crafting bench equivalent from Atziri's Temple); however, doing so will destroy the item it was socketed into.

Certain augments have a limit of one per character. If a character is equipped with multiple pieces of equipment with the same augments, the items socketed with these augments will be disabled.

Augments can be freely socketed to items that are unmodifiable, including corrupted, sanctified, and mirrored items.

### Ancient Augments
Some augments are classified as Ancient Augments, which have a shared limit of one per character. Augments that are considered Ancient Augments include Abyssal eyes, special soul cores found in Atziri's Temple, idols dropped by The Bodach, and runes dropped by The Aberration.

{{Drop enabled base item table
|where=augment_limit='1 Ancient Augment'
|large=1
|responsive=true
|augment_stats=1
}}

### Socket-bound
Socket-bound augments are permanently bound to item they're socketed to. Once socketed, they cannot be removed or replaced in any way. An Orb of Extraction will not return any socket-bound augments and mirrored copies of an item created with a Mirror of Kalandra will retain socket-bound augments.

Socket-bound augments typically modify existing stats on an item or affect how the item can be crafted once socketed.

{{Drop enabled base item table
|where=items.stat_text LIKE "%Socket-bound%"
|large=1
|responsive=true
|augment_stats=1
}}

## Types of augments
Augments come in several types can be used and replaced interchangeably:

* Runes - can drop anywhere.
** Exclusive runes can be obtained from Verisium Remnants, The Ezomyte Megaliths unique map, and The Aberration.
* Soul cores - obtained as rewards in the Trials of Chaos.
** Ancient soul cores can be created using a Core Destabiliser from Atziri's Temple.
* Idols - can drop from Azmerian wisp-possessed monsters.
** Exclusive idols can be obtained from Queen's Rituals and The Bodach.
* Miscellaneous augments:
** Abyssal eyes - obtained as rewards in the Abyssal Depths.
** Congealed mist - Raven-Touched Shard (The Raven Trickster)

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Socketing an augment now shows distinct art representing the augment in that socket, rather than a generic rune image.
}}
{{Version history table row|0.4.0|
* Rune Sockets have been renamed to Augment Sockets.
* Non-jewel items that go into Augment Sockets have been renamed from Socketables to Augments.
* Existing items that have invalid Augment Sockets from the following Limit changes will be unable to be used until the Sockets are once again valid.
}}
{{Version history table row|0.2.0f|
* Sceptres can now have sockets, and we've added a new set of Talisman modifiers for Sceptres to allow upgrades to your Minions at mid to late game.
}}
{{Version history table row|0.2.0e|
* We have now finished adding all of the mods to runes for caster weapons. Desert, Glacial, Storm, Iron, Body, Mind, Rebirth, Inspiration, Stone and Vision runes all now work on Wands and Staves, with their own set of modifiers.
}}
{{Version history table row|0.1.1|
* Socketables such as Runes can now be overwritten by placing another socketable item into the socket.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
