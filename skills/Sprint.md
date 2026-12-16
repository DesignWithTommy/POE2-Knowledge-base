# Sprint
source: https://www.poe2wiki.net/wiki/Sprint
last_edit: 2026-12-10T05:30:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Pages with broken skill links

Sprinting is an action the player can perform to increase their movement speed, at the cost of maneuverability and the risk of being Heavy Stunned when hit. It is executed when the player keeps holding down the dodge roll button when the dodge roll animation completes.

__TOC__

## Mechanics
 falling over after being hit while sprinting.]]
Sprinting grants 50% increased movement speed. While sprinting with WASD controls, holding down the WASD-assigned buttons can be used to manually change the direction the character is sprinting in (though they are unable to make sharp turns while sprinting). Otherwise, sprinting will default to following the direction of the mouse cursor relative to the character. There is an option in the settings menu to have the dodge roll keybind toggle sprint instead of requiring it be held down.

Sprinting can be performed indefinitely, but will end if the player uses a skill, releases the dodge roll button, or runs into a wall, obstacle, any unit with collision (enemy or ally), or otherwise impassable terrain or object. If sprinting ends from releasing the button or collision, a short stopping animation will occur. This animation can be cancelled using a skill or performing a dodge roll.

If hit by an enemy while sprinting, the character will be Heavy Stunned and knocked down. There is a short grace period during the initial startup of the sprint animation that prevents this from happening. Unwavering Stance and the Pathfinder passive skill Running Assault prevent the user from getting immediately knocked down while sprinting.

Players will be unable to sprint if the dodge roll is disabled, such as if the character has page=Blink enabled.

Sprinting will remove Stealth.

## Related unique items
These unique items have effects related to sprint:
{{Drop enabled unique item table
|where= items.stat_text LIKE "%sprint%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to sprint:
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%sprint%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to sprint:
{{Query ascendancy passive skills
|where= passive_skills.stat_text LIKE "%sprint%"
}}

### Keystones
The following Keystones are related to sprint:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%sprint%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Sprinting no longer prevents heavy stun buildup decay.
}}
{{Version history table row|0.3.0c|
* There is now a short grace period at the start of a sprint where being hit will not heavy stun you. This is equal to the minimum sprint duration, so you can now never be stunned out of an accidental sprint. The minimum sprint duration has been increased slightly to support this change.
* Fixed a bug where you could be unable to dodge roll out of sprinting with the "Keep Sprinting While Moving" option selected.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
* When holding down the dodge roll button, your character will now go into a sprint after they finish the roll. Sprint is available on all character classes, and there is no limitation to how long you can sprint for.
* The primary purpose of this sprint feature is to make navigating areas faster when out of combat, though if you do take a hit while sprinting, you will fall to the ground.
}}
{{Version history table end}}
