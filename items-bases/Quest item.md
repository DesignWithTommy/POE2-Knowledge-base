# Quest item
source: https://www.poe2wiki.net/wiki/Quest_item
last_edit: 2026-12-14T20:59:16Z
categories: Item classes, Quest items

Quest item is an item class for items related to quests; they may be required to progress the quest or a reward for completing a quest or objective, such as killing a specific unique enemy.

Quest items cannot be traded or placed in a stash. They can be dropped on the ground; if they lose the item by changing instances the player may be required to return to the item's source, monster, or NPC to obtain it again.

## List of quest items
{{Query base item
|where=
    items.class_id="QuestItem" 
    AND (items.name NOT LIKE "%Book of %"
    AND items.name NOT LIKE "%Uncut%Gem%"
    AND items.name NOT LIKE "Venom Draught of %"
    AND items.name NOT LIKE "Gem% Skull"
    AND items.name NOT LIKE "The Flame Core"
    AND items.name NOT LIKE "Head of the Winter Wolf"
    AND items.name NOT LIKE "Candlemass' Essence"
    AND items.name NOT LIKE "Sulphite Potion"
    AND items.name NOT LIKE "Molten One's Gift"
    AND items.metadata_id NOT LIKE "%SkillBook%"
    AND items.metadata_id NOT LIKE "%/Tattoo%"
    AND items.name NOT LIKE "%'s Boon%"
)
|large=1
|flavour_text=1
}}

### Local Items
InstanceLocalItems are a special type of quest items. They are always used in the area they are found in and will be dropped upon leaving the area. 

If you get killed while inside the area, the item is lost as well, but can be found again in the new instance, where the character respawned.

{{Query base item
|where=
    items.class_id="InstanceLocalItem" 
|large=1
|flavour_text=1
|drop_areas=1
|drop_text=1
}}

### Uncut gems
The tutorial quest {{ql|Reaching Clearfell}} provides a quest item version of a Level 1 Uncut Skill Gem as a reward.

{{Query base item
|where= items.metadata_id = "Metadata/Items/Gems/SkillGemUncutQuest1" 
|large=1
}}

### Books of Specialisation
Books of Specialisation grant two regular and two weapon set passive skill points. A total of 24 Weapon Set Passive Skill points can be acquired for each character. While most of them come from using a Book of Specialisation, some of them come from differently named items or rewards. Sacrificial Heart cannot be used directly, and instead can be sacrificed in Aggorat to gain the equivalent points.

{{Item table
|where = items.class_id = "QuestItem"
  AND (items.name = "Book of Specialisation"
  OR items.description LIKE "%Weapon Set Passive%"
  OR items.help_text LIKE "%Weapon Set Passive%")
  AND items.name != "Olroth's Boon"
  AND items.is_in_game = true
|orderBy = items.metadata_id, items.name
|description=1
|help_text=1
|drop_text=1
}}

### Permanent character bonuses
Certain quest items obtained after killing specific unique monsters or interacting with certain points of interest in the acts provide permanent increases to stats for the character such as life, spirit or resistances when used.

All obtained bonuses are displayed on the middle ring of the passive skill tree. Bonuses with a choice can be reallocated at a respecialisation NPC for free - none of the choices are permanent.

* Head of the Winter Wolf - Beira of the Rotten Pack: Permanently grants +10% to Cold Resistance.
* Gembloom Skull - The King in the Mists: Permanently grants +30 to Maximum Spirit.
* Candlemass' Essence - Candlemass, the Living Rite: Permanently grants +20 to maximum Life.
* Corpse-snake Venom obtained in The Venom Crypts can be turned in for one of Venom Draught of Stone, Venom Draught of the Veil, or Venom Draught of Clarity.
* The Flame Core - Blackjaw, the Remnant: Permanently grants +10% to Fire Resistance.
* Gemrot Skull - Ignagduk, the Bog Witch: Permanently grants +30 to Maximum Spirit.
* Shark Fin - Great White One: Can be turned in for one of Kaom's Lesson or Rakiata's Lesson.
* Blank Tattoos obtained in the Halls of the Dead can be turned in for +5 to an attribute or +5% to an elemental resistance.
** Blank Tattoo of Ngamahu: Fire Tattoo of Ngamahu or Strength Tattoo of Ngamahu
** Blank Tattoo of Tawhoa: Lightning Tattoo of Tawhoa or Dexterity Tattoo of Tawhoa
** Blank Tattoo of Tasalio: Cold Tattoo of Tasalio or Intelligence Tattoo of Tasalio
* Mysterious Vial - The Cisterns: Permanently grants 5% increased Maximum Life.
* Gemcrust Skull - Heart of the Blight: Permanently grants +40 to Maximum Spirit.
Other permanent character boosts that are not items:

* {{Ql|Ancient Vows}} - Valley of the Titans: Choose one of 30% increased Charm Charges gained or 30% increased Charm Effect Duration. Both options also grant +1 to Charm Slot.
* Sisters of Garukhan - The Spires of Deshar: Permanently grants +10% to Lightning Resistance.
* Goddess of Justice - Abandoned Prison: Choose one of 30% increased Mana Recovery from Flasks or 30% increased Life Recovery from Flasks.
* Navali's Rest - Eye of Hinekora: Permanently grants 5% increased maximum Mana.

An extremely rare 10-rune Verisium Remnant can be inscribed to gain a Boon item that gives permanent stat bonuses:
* Medved's Boon: 5% increased maximum Life and Mana
* Olroth's Boon: 1 Weapon Set passive skill point
* Uhtred's Boon: +10 to Spirit
* Vorana's Boon: +5% to all Elemental Resistances

#### Consumable character bonuses
{{Query base item
|where=
    items.class_id = "QuestItem" 
    AND items.name NOT LIKE "Book%"
    AND (items.description LIKE "Grants%" AND items.description NOT LIKE "%Grants%Passive skill point%")
    OR items.name = "Olroth's Boon"
|large=1
|flavour_text=1
|description=1
|drop_text=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}

{{Sister|poewiki}}
