# Augment socket
source: https://www.poe2wiki.net/wiki/Augment_socket
last_edit: 2026-12-12T03:33:46Z
categories: Item mechanics

{{about|sockets on equipment|other uses |Socket}}

Augment sockets (also known as rune sockets or item sockets) are slots found on weapons and armour into which augments can be placed to provide additional bonuses for equipping the item.

__TOC__

## Mechanics
### Augments
{{main|Augment}}
Augments can be placed in augment sockets to add an enchantment to the item. Once socketed, augments cannot normally be removed. They can be replaced by socketing another augment over the existing one, destroying it.

### Adding sockets
Sockets can be added to equipment through the use of Artificer's Orb up to a limit. By default, body armours and two-handed weapons can have up to two sockets, while other types of armour and weapons can have up to one. Quivers and jewellery cannot have sockets added with an Artificer's Orb. 

An item can gain an additional socket as result of corruption, bypassing the usual limit. In high level areas, items have a chance to drop as an Exceptional base with an additional augment socket. Additionally, certain items may have additional sockets beyond the normal limit, such as Grasping Ring and Morior Invictus. The additional sockets from exceptional items, hidden item modifiers, and corruption can stack, though an item can never have more sockets than the number of grid space the item takes up.

## Related base items
These item bases contain additional sockets:
{{Drop enabled base item table
|where=items.stat_text LIKE "%Has%Socket%" AND items.stat_text NOT LIKE "%Socketed%Skill%" AND items.stat_text NOT LIKE "%Has no sockets%"
|large=1
|level=1
|stat=1
}}

## Related Unique items
These unique items have modifiers related to sockets:
{{Drop enabled unique item table
|where=items.stat_text LIKE "%Sockets%"
|large=1
|base_item=1
|level=1
|stat=1
}}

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
{{Version history table row|0.3.0|
* Items that can have a maximum of 2 Sockets now have a very low chance of generating with 3 Sockets in high tier Maps.
* Items that can have a maximum of 1 Socket now have a very low chance of generating with 2 Sockets in high tier Maps.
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

{{sister|poewiki}}
