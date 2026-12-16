# Dodge roll
source: https://www.poe2wiki.net/wiki/Dodge_roll
last_edit: 2026-09-18T14:59:38Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

Dodge roll is a movement skill that is possessed by default on all characters. It does not require a skill gem slot, and has a dedicated keybind {{key press|space}} by default. Holding the dodge roll button will cause your character to sprint.

__TOC__

## Mechanics
* Dodge roll grants stun resistance, but does not grant invulnerability. Avoids projectiles and melee attacks at start of roll for 529/1000 of its total roll time.
* Dodge roll has no cooldown or cost by default.
* Dodge roll moves the player 4.6 metres in a direction.
* Dodge roll cannot be used to cross gaps or crossable terrain obstacles (e.g. small fences) or move between different elevations.
* Dodge roll reduces the player's character size to 0 units during the skill animation. This allows the user to roll through enemies if there is a small gap between them, but they can still get stuck if completely surrounded. 
* Certain small monsters can get pushed away by the player while dodge rolling.
* Rolling covers more initial distance but travels the same total distance as base movement speed (walking/running) over its entire duration. Roll speed is affected by movement speed. Compared to regular movement, it allows for quicker reactions against hazards but is not an overall speed boost.
:* Modifiers to dodge roll distance (e.g. Surefooted Sigil) do not increase the time it takes to complete the dodge roll, but instead cause it to cover a larger distance in the same time. It is effectively a speed multiplier for dodge roll overall.
* Dodge roll's animation cannot be modified by skill speed. However, it is affected by action speed.
* Dodge roll will forcibly cancel most skills, but it cannot cancel itself. Skills stop spending mana or other costs if cancelled.

### Formula
 M = effective movement-speed multiplier
 R = 1 + dodge-roll-speed bonus / 100
 S = effective action-speed multiplier
 A = added roll distance in metres
 Distance = floor((4.6 + A) × sqrt(M) × 10) / 10
 Duration = base animation duration / (sqrt(M × R) × S)

### Modifying dodge roll
Certain skills and passives can modify Dodge roll or change its functions entirely.

* The Bulwark keystone removes the damage avoidance granted during a dodge roll, but grants consistent damage reduction while dodge rolling.
* The Unwavering Stance keystone disables dodge roll entirely, but grants immunity to light stun.
* page=Blink is a persistent buff skill that changes your dodge roll into a teleport spell with a cooldown and no longer count as dodge roll.
* The Future-Past buff skill from Hinekora's Sight prevents dodge roll from avoiding damage while you have Foresight, but getting hit while dodge rolling with Foresight will restore your life to full and briefly prevent death afterwards.

## Related skill gems
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (items.stat_text LIKE "%dodge%" OR skill_gems.gem_description LIKE "%dodge%")
|gem_tier = 1
}}

## Related unique items
These unique items have effects related to Dodge Roll:
{{Drop enabled unique item table
|where= items.stat_text LIKE "%dodge%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to dodge roll:
{{Query base passive skills
|where=passive_skill_stats.id LIKE "%dodge%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to dodge roll:
{{Query ascendancy passive skills
|where= passive_skills.stat_text LIKE "%dodge%"
   OR passive_skills.name = "Grasp of the Void"
}}

### Keystones
The following Keystones are related to dodge roll:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%dodge%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0c|
* Dodge Roll Effects and Level-up Effects are now listed under their own sections in the 'Extra' tab of the Cosmetics panel.
}}
{{Version history table row|0.3.0|
* Using page=Blink no longer counts as dodge rolling.
}}
{{Version history table row|0.1.1|
* More Monsters are now able to be pushed while dodge rolling. This generally applies to most Monsters smaller than a Skeleton.
* Fixed a bug where you could briefly be unable to perform any skills if you tried to interact with an object and dodge rolled at the same time.
* Fixed a bug where some interactables couldn't be cancelled by using dodge roll.
* Fixed a bug with dodge roll which allowed the player to roll through Bone Walls and Frost Walls.
* Fixed a bug with dodge roll which allowed the player to roll off of The Ardura Caravan Ramp.
}}
{{Version history table row|0.1.0d|
* Player size is now set to Zero units while dodge rolling instead of One unit.
* Some smaller monsters can now be pushed while dodge rolling. This includes monsters such as the Adorned Beetles in Keth.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
