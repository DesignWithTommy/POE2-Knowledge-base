# Jewel Socket
source: https://www.poe2wiki.net/wiki/Jewel_Socket
last_edit: 2026-11-03T08:20:24Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Passive skills

Jewel Sockets allow a jewel to be socketed into it, granting its bonuses to your character. There are a total of 12 Jewel Sockets on the passive tree. Equipments can also have jewel sockets.

## Mechanics
Jewels can be freely unsocketed from jewel sockets unless it would cause a passive skill tree setup to be disconnected. Jewel Sockets cannot be allocated to one Weapon Set passive tree.

Jewels that have been socketed to jewel sockets that are not from the main passive tree (e.g. from the {{psl|Crystalline Phylactery}} notable or granted by equipment) do not interact with the passive tree. Jewel modifiers that affect passive skills in radius of the jewel are disabled while in these sockets, and they are never considered to be within radius of any other jewels. They are unaffected by jewels that affect other "Jewel Socket Passive Skills", such as The Adorned.

Jewels socketed into items do not count as an additional equipped item, but do count as a socketed jewel for effects that count jewels. If an item modifier granting a jewel socket is removed or replaced, the jewel socket itself is also removed. Items with socketed jewels cannot be modified in most cases until the jewel is removed.

Jewel sockets from items replace that many augment sockets for that base type, if possible. For example, a page=Loreweave with You can only Socket 1 Sapphire Jewel in this item can only gain up to 1 Jewel Socket and 1 Augment Socket by default. An item cannot have more combined Jewel and Augment sockets than the item's inventory size.

### Sinister Jewel Socket
{{Keyword infobox|SinisterJewelSockets}}
Sinister Jewel Sockets are extra jewel sockets granted by Voices and Zarokh's Gift instilled notable. They are located directly to the left of the character's portrait at the centre of the passive skill tree. Unique jewels cannot be placed in Sinister Jewel Sockets.

Sinister Jewel Sockets are not considered to be part of the passive tree. Jewels in Sinister Jewel Sockets are never considered to be in radius of any jewel, including other jewels in Sinister Jewel Sockets.

## Related items
### Base items
{{Item table
|where=items.stat_text LIKE "%Jewel%" AND items.rarity_id LIKE "%Normal%" 
|large=1
|level=1
|stat=1
}}

### Unique items
These unique items have modifiers related to sockets:
{{Drop enabled unique item table
|where=items.stat_text LIKE "%Jewel socket%"
  OR items.name = "Loreweave"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.stat_text LIKE "%jewel%"
|large=1
|augment_stats=1
}}

## Related passive skills
* Zarokh's Gift is an instill-exclusive passive that adds an additional Sinister Jewel Socket. It requires a Potent Liquid Melancholy, Potent Liquid Ferocity, and a Potent Liquid Contempt.
* The Lich and Abyssal Lich ascendancy classes can each grant a jewel socket through the ascendancy passive {{psl|Crystalline Phylactery}}.

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* 12 Jewel Sockets have been removed from the Passive Skill Tree. Existing characters with Jewels in these removed sockets can reclaim their Jewels to their main inventory using the new /reclaimjewels chat command.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
