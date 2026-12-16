# The Genesis Tree
source: https://www.poe2wiki.net/wiki/The_Genesis_Tree
last_edit: 2026-10-07T16:06:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with unconfirmed statements, Breach, Encounters, Newly released content

{{New content|0.5.0}}

The Genesis Tree is a type of crafting mechanic located in the Monastery of the Keepers. Using Hiveblood and wombgifts collected from Breach monsters, the Genesis Tree can birth items. The tree's wombs have a set of passive skills that can be allocated to modify the outcome of the crafts.

## Mechanics
Crafting with the Genesis Tree requires two components: Hiveblood, which is automatically gained at the end of breach encounters based on Breach monsters killed; and a Wombgift, which can drop at the end of Breach encounters or can be found in breach chests in Hive Fortresses.

The Genesis Tree has four different "wombs", each corresponding to a different reward type: currency, ring, amulet, belt; plus a fifth tree-less womb for crafting page=Breachstones from Revelatory Wombgifts. Each womb slot accepts only its specific type of wombgift. Once a wombgift is placed in a slot, press the button below the placed wombgift to spend the indicated amount of Hiveblood and create an item.

Each womb tree has 10 or 15 passive points that can be allocated to them, which is enough to spec only about 1/6th of the total available passive tree nodes. Passives on the Genesis Tree can be freely respecced with no cost.

The Genesis Tree can generate exclusive item bases, as well as catalysts used to add quality to jewellery and jewels. It can also create rings and amulets with exclusive caster or minion explicit modifiers.

All collected Hiveblood with automatically go to the Genesis Tree. The Genesis Tree can hold up to 100,000{{confirm}} Hiveblood.

Holding Ctrl while left clicking the "Use Wombgift" button will change the cursor to quick-use other wombgifts by left-clicking them.

### Unlocking Womb passive nodes
Each of the four wombs (Currency, Amulet, Ring, and Belt) initially has all passive tree nodes locked and unassignable. Birthing an item will unlock 3-5 nodes in pre-determined sequence. It takes about 10 birthings in each womb to fully unlock that womb's passive tree. The level of the Wombgifts does not matter for unlocking, so using lower level Wombgifts may be desirable while unlocking to save on Hiveblood. Very low level Wombgifts can cost one fifth or less to birth than the highest level ones.

### Unlocking Womb passive points
Each of the four wombs has 10 or 15 passive points each that must be unlocked, separately from unlocking the ability to assign the passive tree nodes. A total of 8 passive points for each womb are unlocked by progressing the Keepers of the Flame quest:
* Enter a map with a Breach Hive: 2 points
* Complete a Breach Hive for the first time: 1 point
* Complete a Hive Fortress encounter: 1 point
* Kill It That Was Esh and It That Was Tul: 2 points
* Kill Xesht, We That Are One: 2 points 

On the Breach Atlas Passive Tree, Diverse Control grants 2 points for each womb, Exquisite Design grants 5 points for the Amulet womb, and Growing Wealth grants 5 points for the Currency womb.

## List of wombs
### Currency item womb
Wombgift: Lavish Wombgift

Exclusive items: Catalysts, Essence of the Breach, Altered Collarbone, Breach Splinter

{{Query base passive skills
|where=passive_skills.id LIKE "%BrequelTreeCurrency%"
}}

### Ring womb
Wombgift: Signet Wombgift

Exclusive items: Breach Ring, Refined Breach Ring, Biostatic Ring, Vitalic Ring, Mnemonic Ring, Kinetic Ring, Oneiric Ring, Grasping Ring

{{Query base passive skills
|where=passive_skills.id LIKE "%BrequelTreeRing%"
}}

### Amulet womb
Wombgift: Ornate Wombgift

Exclusive items: Lament Amulet, Portent Amulet, Absent Amulet

{{Query base passive skills
|where=passive_skills.id LIKE "%BrequelTreeAmulet%"
}}

### Belt womb
Wombgift: Banded Wombgift

Exclusive items: Forking Belt, Stalking Belt, Invoking Belt, Sinew Belt

{{Query base passive skills
|where=passive_skills.id LIKE "%BrequelTreeBelt%"
}}

### Breachstone
Wombgift: Revelatory Wombgift

Exclusive items: page=Breachstone

## List of Genesis Tree exclusive modifiers
{{Query spawnable modifiers
|where= mods.domain = 1
  AND mod_spawn_weights.tag LIKE "genesis_tree%"
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.3|
* Improved the user experience when consuming Breach Fruits in large quantities. You can now Ctrl+Click the button that normally births a Wombgift to activate the cursor into a mode where you can rapidly click all the Wombgifts in your inventory and drop the items.
}}
{{Version history table row|0.5.2|
* Added a new Necrotic Catalyst which adds quality that enhances Minion Modifiers on a Ring or Amulet. There is also a Refined Necrotic Catalyst, both of which are available through the Genesis Tree.
}}
{{Version history table row|0.5.1|
* Additional Rares spawned when an Unstable Breach stabalises will now always spawn, regardless of if Vruun is going to spawn or not. Vruun will now spawn after all the rares are killed.
* Breach Monster density now correctly increases the number of monsters in the Breach. This now stacks additively with Pack Size, relevant descriptions will be updated in a future patch.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Breach}}
{{Navbox Endgame}}
{{sister|poewiki}}
