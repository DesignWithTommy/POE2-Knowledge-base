# Rune
source: https://www.poe2wiki.net/wiki/Rune
last_edit: 2026-12-09T16:21:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Runes

{{Keyword infobox|Rune}}
Runes are a type of augment that can be socketed to equipment to add an enchantment modifier to the item. Runes area split into two groups: Ezomyte runes, which drop globally or in The Ezomyte Megaliths, and Kalguuran runes that drop exclusively from Verisium Remnants or Expedition encounters.

## Mechanics
Lesser runes can be upgraded into their regular version by combining three copies on the Forgemaster's Bench, as well as the regular runes into their Greater versions.

Some runes have a limit of 1 per character. If your character has multiple items with the same rune equipped, the items with those runes will be disabled.

The Shaman ascendancy passive {{psl|Wisdom of the Maji}} and Fox Idol causes the user to gain an additional Bonded enchantment from Runes. Bonded modifiers will only be active while the user can explicitly gain the effects of them.

## Sources
* Most Lesser, regular, Greater, and endgame runes are part of the core drop pool.
* The Ezomyte Megaliths drops specific endgame runes.
** Despite having the word "Greater" in their names, they do not have Perfect versions.
* Verisium Remnants drop exclusive runes based on their runeshape combination.
** All runes related to Runic Ward can only be acquired from Verisium Remnants.
** Perfect runes are obtained by using a Masterwork Rune on a socketed Greater rune. Note that this cannot be done on unsocketed Greater runes. Perfect runes can be extracted using an Orb of Extraction. The Reforging Bench cannot be used to create Perfect runes.
** An Aldur's Legacy can be used on a compatible Ezomyte or Kalguuran unique item to destroy it and gain a Legacy rune that grants an effect based on the sacrificed unique. Legacy runes have a shared limit of one.
* Emergent runes drop from The Aberration.

## List of Ezomyte runes
### Lesser runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.tags HOLDS "rune_lesser"
  AND augments.stat_text NOT LIKE "%Runic Ward%"
|large=1
|drop_level=1
|drop_level_maximum=1
|augment_stats=1
}}

### Regular runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.tags HOLDS "rune_normal"
  AND augments.stat_text NOT LIKE "%Runic Ward%"
|large=1
|drop_level=1
|drop_level_maximum=1
|augment_stats=1
}}

### Greater runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.tags HOLDS "rune_greater"
  AND augments.stat_text NOT LIKE "%Runic Ward%"
|large=1
|drop_level=1
|augment_stats=1
}}

### Endgame runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.metadata_id LIKE "%RuneSpecial%"
  AND items.is_drop_restricted = False
  AND augments.stat_text NOT LIKE "%Runic Ward%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
}}

### List of exclusive runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.metadata_id LIKE "%RuneSpecial%"
  AND items.is_drop_restricted = True
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
}}

## List of Kalguuran runes
### Ward runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.is_drop_restricted = True
  AND items.drop_text LIKE "%remnant%"
  AND items.name NOT LIKE "%Perfect%Rune%"
  AND items.name NOT LIKE "Legacy of%"
  AND (items.name LIKE "%Ward%"
  OR items.name LIKE "%Charging%")
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
|orderBy = items.metadata_id ASC
}}

### Ancient runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.metadata_id LIKE "%RuneOfTheAncients%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
|orderBy=items.name
}}

### Other Remnant runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.is_drop_restricted = True
  AND items.drop_text LIKE "%remnant%"
  AND items.name NOT LIKE "%Perfect%Rune%"
  AND items.name NOT LIKE "Legacy of%"
  AND items.name NOT LIKE "%Ward%"
  AND items.name NOT LIKE "%Charging%"
  AND items.metadata_id NOT LIKE "%RuneOfTheAncients%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
|orderBy = items.metadata_id ASC
}}

### Perfect runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "%Perfect%Rune%"
|large=1
|drop_level=1
|augment_stats=1
|drop_text=1
}}

### Aberration runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "%Emergent%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
}}

### Aldur's Legacy runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.name LIKE "Legacy of%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|drop_text=1
}}

## Drop disabled runes
{{Item table
|where = items.class_id = "SoulCore"
  AND (items.name LIKE "%Rune%" OR items.name LIKE "Legacy of%")
  AND items.drop_enabled = false
  AND items.is_in_game = true
|augment_stats=1
}}

## Related Unique items
{{Drop enabled unique item table
|where=items.stat_text LIKE "%Rune%"
  AND items.name != "Eyes of the Runefather"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
### Ascendancy passive skills
The following Ascendancy passive skills are related to runes:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%rune%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.1b|
* Fixed a bug which allowed you to 'upgrade' Runes, Liquid Emotions and Catalysts in the Essence Stash Tab, which could cause items to be deleted in certain cases.
}}
{{Version history table row|0.2.1|
* Added 21 new Endgame Runes.
}}
{{Version history table row|0.2.0f|
* As each new Rune Tier is unlocked we are removing the lower runes from the drop pool. This is to stop you getting spammed with lesser runes at high levels.
* Lesser Runes no longer drop past level 31.
* (Medium) Runes no longer drop past level 52.
* Overall past level 52 you will now drop more Greater Runes than currently, but Lesser Runes and Runes will no longer drop.
* Rogue Exiles will always have appropriate Tier Runes socketed into dropped items relative to their item levels.
* Fixed a bug where Attribute Runes could not be socketed in Wands and Staves.
* Fixed a bug where modifiers provided by Runes were not being displayed on Wands and Staves.
* Runes now display the level requirement of the added enchantment on the rune itself. {{Undocumented}}
}}
{{Version history table row|0.2.0e|
* We have now finished adding all of the mods to runes for caster weapons. Desert, Glacial, Storm, Iron, Body, Mind, Rebirth, Inspiration, Stone and Vision runes all now work on Wands and Staves, with their own set of modifiers.
* Renly's abandoned shop in Ogham Village now also has a Blank Rune which Renly can forge into any elemental rune of your choosing in case you didn't find any up to that point.
* Added 3 new types of runes for attributes allowing you to fix early game requirement issues: Adept, Robust and Resolve.
* Added a Rune to a fixed location in The Titan Grotto.
}}
{{Version history table row|0.2.0|
* Runes now have 3 tiers, for example the Storm Rune has been split into a Lesser Storm Rune, a Storm Rune and a Greater Storm Rune. You are able to reforge 3 Lesser Runes for 1 regular Rune of that type, and reforge 3 regular Runes for 1 Greater Rune of that type.
* Doubled the drop rate of Runes.
* You can no longer reforge 3 Runes to obtain a random Rune in return.
* Regular runes have received new 2D art.{{undocumented}}
}}
{{Version history table row|0.1.1|
* Socketables such as Runes can now be overwritten by placing another socketable item into the socket.
}}
{{Version history table row|0.1.0d|
* Runes now sell to vendors for more Gold.
* Updated the description on Runes to clarify that once socketed they cannot be replaced.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
