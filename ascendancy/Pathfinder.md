# Pathfinder
source: https://www.poe2wiki.net/wiki/Pathfinder
last_edit: 2026-12-10T13:45:42Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy classes, Ranger ascendancy classes

{{Ascendancy class
|name = Ranger3
|flavour_text = There are venoms and virtues aplenty in the wilds, if you know where to look.
}}

Pathfinder is an Ascendancy class for the Ranger.

## Overview
The Pathfinder is a survival specialist with a focus in flasks, mobility, and flexibility with the passive skill tree.  Enduring Elixirs allows her life flasks to continue recovering her life even after recovering to full, and she can learn one of five Concoction skills to turn her mana flask into a source of damage. Relentless Pursuit and Running Assault keeps her mobile by mitigating effects that can reduce her movement speed or stop her entirely. The Pathfinder can gain a second starting point on the passive skill tree with Path Seeker and gain additional choices of stat bonuses on the travel nodes from Traveller's Wisdom. Other passives include Overwhelming Toxicity to double the number of poison stacks, and Sustainable Practices to gain elemental damage reduction from evasion.

## Passive skills
### Notable skills
Pathfinder has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! colspan=2 | Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable6|format=tablerow}} || {{n/a}} || Life Flask Charges
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable5|format=tablerow}} || || Evasion
|-
| rowspan=2 | Path Seeker 
{{psl|id=AscendancyRanger3Notable8_1|format=tablerow}}
| rowspan=2 |— || rowspan=2 | Passive Points
|-
{{psl|id=AscendancyRanger3Notable8_3|format=tablerow}}
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable9|format=tablerow}} || Path Seeker || Passive Points
|-
| rowspan=5 | Brew Concoction
{{psl|id=AscendancyRanger3Notable7_1|format=tablerow}} 
| rowspan=5 | — || rowspan=5 | Mana Flask Charges
|-
{{psl|id=AscendancyRanger3Notable7_2|format=tablerow}} 
|-
{{psl|id=AscendancyRanger3Notable7_3|format=tablerow}} 
|-
{{psl|id=AscendancyRanger3Notable7_4|format=tablerow}} 
|-
{{psl|id=AscendancyRanger3Notable7_5|format=tablerow}} 
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable4|format=tablerow}}|| {{n/a}} || Poison Effect
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable2|format=tablerow}} || {{n/a}} || Skill Speed
|-
| colspan=2 {{psl|id=AscendancyRanger3Notable1_|format=tablerow}} || Relentless Pursuit || Skill Speed
|}

### Minor skills
Pathfinder has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Pathfinder"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Running Assault Ascendancy Passive Skill now grants 40% less Movement Speed Penalty from using Skills while moving (previously 30%).
* The Sustainable Practices Ascendancy Passive Skill now grants 60% of Evasion Rating also grants Elemental Damage reduction (previously 50%).
* Shattering Concoction:
** Shattering Concoction: Now has 90-281% Added Attack Damage effectiveness (previously 70-185%).
** Shattering Concoction: Now has 12% Critical Hit Chance (previously 11%).
** Shattering Concoction: Now grants 20% increased Freeze Duration.
** Shattering Concoction: Quality now grants 30% increased Exposure Effect (previously 20% increased Freeze Duration).
* Fulminating Concoction:
** Fulminating Concoction: Now has 90-281% Added Attack Damage effectiveness (previously 70-185%).
** Fulminating Concoction: Now has 9% Critical Hit Chance (previously 8%).
** Fulminating Concoction: Quality now grants 30% more Magnitude of Shock inflicted (previously 40% more chance to Shock).
* Explosive Concoction:
** Explosive Concoction: Now deals 17 to 25 Fire Damage at Gem level 1 (previously 14-21), scaling up to 461 to 691 damage at Gem level 20 (previously 384 to 576).
** Explosive Concoction: Now has 100-408% Added Attack Damage effectiveness (previously 70-185%).
** Explosive Concoction Mini Flasks: now has 80-327% Added Attack Damage Effectiveness (previously 50-145%).
** Explosive Concoction: Explosion Radius is now 2 metres (previously 1.8 metres).
** Explosive Concoction Mini Flasks: Explosion Radius is now 1.4 metres (previously 1.2 metres).
* Bleeding Concoction:
** Bleeding Concoction: Now has 70-218% Added Attack Damage effectiveness (previously 70-185%).
}}
{{Version history table row|0.5.0|
* The Overwhelming Toxicity Notable Passive Skill now grants 50% less Poison Duration (previously 35%).
* The Running Assault Notable Passive Skill now grants 30% less Movement Speed Penalty from using Skills while moving (previously 50%).
}}
{{Version history table row|0.4.0|
* Contagious Contamination has been Removed.
* Practical Remedies has been Removed.
* Running Assault now also grants Cannot be Heavy Stunned while Sprinting.
* Added a new Path Seeker multi-choice Ascendancy Passive Skill with the following choices: Path of the Warrior - Can Allocate Passives from the Warrior's starting point, Path of the Sorceress - Can Allocate Passives from the Sorceress's starting point. Each choice also Grants 4 Passive Skill Points.
* Traveller's Wisdom now requires Path Seeker. Traveller's Wisdom now instead grants Attribute Passive Skills offer additional Options:
** 5% increased Damage
** 5% increased Global Defences
** 5% increased Cost Efficiency
}}
{{Version history table row|0.3.0|
* The Sustainable Practices Notable Passive Skill now grants 50% of Evasion Rating also grants Elemental Damage Reduction (previously 30%).
* Poisonous Concoction, granted by the Poisonous Concoction Notable Passive Skill choice, has been renamed to Acidic Concoction. This Concoction Consumes charges from your Mana Flask to throw a flask that explodes, dealing Physical Attack damage in an area. The thrown flask Consumes Poison on Hit to cause an Acidic Burst which deals Damage based on the highest expected remaining Damage of Poison on the target. Acidic Concoction and Acidic Burst cannot Poison. Acidic Burst causes Life loss equal to 150% of the expected remaining damage of the consumed poison, and has 30% more area of effect per poison affecting the enemy.
* Fulminating Concoction, granted by Fulminating Concoction Notable Passive Skill choice, no longer inflicts Lightning Exposure on hit. It now has 50% more Shock Effect. Quality now grants 0-40% more chance to Shock (previously 0-20% increased effect of Lightning Exposure).
* Shattering Concoction, granted by the Shattering Concoction Notable Passive Skill choice, now inflicts Elemental Exposure on hit instead of just Cold Exposure. Now freezes enemies on hit that are primed for freeze. Quality now grants 0-20% increased freeze duration, instead of 0-20% increased effect of Cold Exposure.
* Bleeding Concoction, granted by the Bleeding Concoction Notable Passive Skill choice, no longer has 200% more Magnitude of Bleeding inflicted. Now Aggravates Bleeding on targets hit.
* Explosive Concoction, granted by the Explosive Concoction Notable Passive Skill choice, no longer has 200% more magnitude of ignite inflicted, and no longer inflicts Fire Exposure on hit. Now fires up to four additional mini flask projectiles at ignited enemies. Quality now grants +0-2 additional mini flask projectiles thrown at ignited enemies, instead of
* Explosive Concoction quality no longer grants effect of fire exposure, instead granting up to two additional mini flask projectiles thrown at ignited enemies, instead of 0-20% increased Fire Exposure effect.
}}
{{Version history table row|0.2.0|
* The Running Assault Ascendancy Passive Skill now grants 50% less Movement Speed penalty from using Skills while moving (previously 30%). The location of this Passive Skill has been swapped with Relentless Pursuit.
* The Connected Chemistry Ascendancy Passive Skill has been removed. Enduring Elixirs no longer has a prerequisite.
* Added a new multi-choice Practical Remedies Ascendancy Passive Skill that provides the ability to allocate Grounding Stick, Dousing Vial, or Thawing Campfire, which provide Immunity to Shock, Immunity to Ignite, and Immunity to Freeze respectively.
* Added a new Sustainable Practices Ascendancy Passive Skill which provides 30% of Evasion Rating also grants Elemental Damage Reduction. Requires Practical Remedies.
}}
{{Version history table row|0.1.0e|
* Concoction skills from the Pathfinder Ascendancy Class now consume 3 charges from Mana Flasks (from 5). Their damage has been increased and deal approximately 66% more Damage when the skill is Level 20. In addition the base added damage has been increased by at least 50% for all Concoction skills, with Poisonous and Bleeding Concoction receiving greater damage buffs. 
** Fulminating Concoction now has a Critical Strike Chance of 8% (from 6%), Shattering Concoction now has a Critical Strike Chance of 1% (from 7%), Explosive Concoction now has 100% more chance to Ignite Enemies and 100% more magnitude of Ignites inflicted, Fulminating Concoction now has 100% more chance to inflict Shock and Shattering Concoction now has 100% more Freeze Buildup.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Characters}}
{{sister|poewiki}}
