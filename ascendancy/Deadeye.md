# Deadeye
source: https://www.poe2wiki.net/wiki/Deadeye
last_edit: 2026-12-10T13:37:48Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy classes, Ranger ascendancy classes

{{Ascendancy class
|name = Ranger1
|flavour_text = A woman can change the world with a single well-placed arrow.
}}

Deadeye is an Ascendancy class for the Ranger.

## Overview
The Deadeye is a class focused around ranged offence. She can make her projectile skills more effective by giving them more damage at close or far range and adding an extra projectile. The Deadeye can also gain access to Tailwind, which improves her speed, evasion, and deflection amount as long as she avoids taking damage, or improve her frenzy charge generation and consumption. The Deadeye can also specialise in marks by learning Called Shots to autonomously apply marks on enemies or Bullseye to apply Critical Weakness to marked enemies. She can also summon mirages that fire more projectiles with Mirage Deadeye. 

## Passive skills
### Notable skills
Deadeye has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! colspan=2 |Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
| colspan="2" {{psl|id=AscendancyRanger1Notable5_|format=tablerow}} || {{n/a}} || Frenzy Charge Duration
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable6|format=tablerow}} || Avidity || Frenzy Charge Duration
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable4|format=tablerow}} || {{n/a}} || Projectile Damage
|-
| rowspan="2" | Projectile Proximity Specialisation 
{{psl|id=AscendancyRanger1Notable2_2|format=tablerow}} 
| rowspan="2" | — || rowspan="2" | Projectile Speed
|-
{{psl|id=AscendancyRanger1Notable2_1|format=tablerow}} 
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable1|format=tablerow}} || Projectile Proximity Specialisation || Projectile Speed
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable3|format=tablerow}} || {{n/a}} || Skill Speed
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable7|format=tablerow}} || {{n/a}} || Mark Effect
|-
| colspan=2 {{psl|id=AscendancyRanger1Notable8|format=tablerow}} || Called Shots || Mark Effect
|}

### Minor skills
Deadeye has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Deadeye"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Gathering Winds Ascendancy Passive Skill no longer mentions that you lose all Tailwind on Hit. This is purely a descriptional change, as this is the default behaviour of Tailwind.
}}
{{Version history table row|0.4.0|
* Wind Ward has been Removed.
* Bullseye now requires Called Shots. Bullseye now applies 10 Critical Weakness (previously 5).
* Added a new Mirage Deadeye Ascendancy Passive Skill which grants the Mirage Deadeye Meta Skill. Mirage Deadeye: While active, firing a Ranged Attack Projectile will create a Mirage that uses socketed Ranged Attacks for a short duration, then vanishes. You cannot create another Mirage for a short time after initially creating one.
}}
{{Version history table row|0.3.0|
* The Avidity Notable Passive Skill no longer grants a 30% chance to gain maximum Frenzy Charges when you gain a Frenzy Charge. Instead, it grants a 50% chance to gain an additional Frenzy Charge when you gain a Frenzy Charge.
* The Called Shots Notable Passive Skill no longer lets you apply an additional Mark. Instead it causes your projectiles to chain to marked enemies, and grants the new Called Shots Meta Skill that repeatedly marks enemies near you, bypassing your Mark limit.
* The Eagle Eyes Notable Passive Skill has been renamed to Bullseye. No longer removes the distance-based accuracy penalty. Instead, it applies 5 stacks of Critical Weakness to enemies when you consume a Mark on them.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Characters}}
{{sister|poewiki}}
