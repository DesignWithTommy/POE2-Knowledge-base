# Level
source: https://www.poe2wiki.net/wiki/Level
last_edit: 2026-11-30T04:23:57Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

Level is a common measure comparing characters, items, areas and monsters. These all use the same scale, from 1 to 100. Gems also have a level but this uses a different scale.

## Character level
Characters have a Character level which can be increased by earning experience, starting at 1 with a newly created character and increasing up to a maximum of level 100. Characters gain +12 life, +4 mana, +6 accuracy and one passive point each time they level. Leveling up will also restore most resources to full, as well as flask and charm charges, similarly to using a well.

Character level determines what equipment the character can equip (as well as attributes). It also determines the cost of respeccing passive points and gambling, as well as the item level range of items found at vendors and when gambling.

Character level determines the skill level and number of sockets of granted skills from passives as well as some inherent skills such as Spear Throw. For a list of breakpoints, see {{section link|Gem socket|Skills granted by items and passive skills}}.

## Monster level
Each area has a Monster level which sets the strength of the monsters in that area.  As a rule, every monster in an area has the same level; a notable exception is Lachlann, boss of the Cemetery of the Eternals, who is set 2 levels higher than the area to account for the two additional areas the player must clear before facing him.

During the campaign, each area's monster level is set to give the player a guide as to what level a character should be when attempting that area. When the player has a choice of multiple routes, such as the two dungeons in Act 1's Cemetery of the Eternals or the three horn pieces in Act 2, the game will dynamically adjust the area monster levels to give appropriate difficulty regardless of the player's chosen path.

In the endgame, maps have a monster level based on the tier of Waystone used to create them: a Waystone (Tier 1) will create a level 65 map, increasing one level per tier to level 80 with a Waystone (Tier 16). This level can be increased by one with the Irradiated modifier, and maps with Coalesced Corruption or Cleansed maps can have +1 to Monster Level of Area as a random map modifier; these two modifiers can stack for a total of +2 to monster level.

The monster level for Trial areas is set from the level of the token used to create them. Floors past the first floor in Trial of the Sekhemas will each be one level higher than the previous floor.

## Item level
Most types of item have an Item level which is determined by its source:

* For items dropped by monsters, the item level is equal to the monster's level (which is usually, but not always, the same as the area's monster level). This level is increased by 1 for drops from a {{c|rare|rare}} monster, or 2 for drops from a {{c|unique|unique}} monster.

* For items found in containers such as chests and strongboxes, the item level is equal to the area's monster level, plus any level bonus from strongbox modifiers such as +1 Chest Level.

* Items from vendors have item level equal to the character level, up to a cap for each specific vendor.

The item level can be seen on an item when holding 'Alt' or using inspect mode on controller, on the top row of the item's stat block.

The item level determines what items can drop (called the drop level) and what modifiers can appear on the item, both when dropped and when crafting with currency.

### Required level
Wearable items such as equipment and skill gems have a Required level, which determines what character level is required to equip the item. For equipment this is the highest of the required level of the base item and of any affixes on the item. Required level is shown on the item's stat block below base stats but above implicit and explicit affixes, on the same line as attribute requirements. If no required level is shown, the required level is 1.

The required level usually cannot be higher than the item level, and is often much lower.

Some item classes do not have item level. This includes currency, runes and soul cores.

## Skill levels
All skills have levels. Skills that come from skill gems can have its base level increased with uncut gems, and skills that come from modifiers or passive skills will have their skill levels be based on item or character level, respectively. Support gems do not have levels. Skills have a natural level cap of 20, and their levels can be increased with modifiers, passive skills, and corruption outcomes, up to a hard maximum of 40.

## Version history
{{Version history table header}}
{{Version history table row|0.3.1|
* Players no longer receive Evasion Rating scaling with level. Player base Evasion Rating is now 7 (previously 27). This will result in all classes having a 5% chance to evade baseline at level 1 with no equipment. 
}}
{{Version history table row|0.1.0|
* Introduced to the game
}}
{{Version history table end}}
