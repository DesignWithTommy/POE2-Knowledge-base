# Oracle
source: https://www.poe2wiki.net/wiki/Oracle
last_edit: 2026-12-10T13:29:58Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy classes, Druid ascendancy classes

{{Ascendancy class
|name = Druid1
|flavour_text = There are many paths to achieve your goals... and you see them all.
}}

Oracle is an Ascendancy class for the Druid.

## Overview
The Oracle uses the power of Foresight to outmatch his foes and unlock new abilities. With Fateful Vision, the Oracle can see his future self using a random skill, which gets empowered if he does the same. With Converging Paths, he can bring a future vision of an enemy about to become immobilised into the present to harm it while it's vulnerable. The Oracle can manipulate the odds in his favour with The Lesser Harm to make enemy damage and critical hit chance unlucky, and Forced Outcome to always guarantee his hits become critical hits, at the cost of potential damage. The Unseen Path allows the Oracle to take passives on the passive skill tree no other classes have access to, and Entwined Realities to allocate unconnected passives near keystones. Additionally, Unnamed Heartwood grants additional totem limit and delays their death, and Harmony Within grants an alternative way to use mana as a life pool.

## Passive skills
### Notable skills
Oracle has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
{{psl|id=AscendancyDruid1Notable7|format=tablerow}} || {{n/a}} || Critical Damage Bonus on You
|-
{{psl|id=AscendancyDruid1Notable8|format=tablerow}} || The Lesser Harm || Critical Hit Chance
|-
{{psl|id=AscendancyDruid1Notable6|format=tablerow}} || {{n/a}} || Totem Cast and Attack Speed
|-
{{psl|id=AscendancyDruid1Notable4|format=tablerow}} || {{n/a}} || Immobilisation Buildup
|-
{{psl|id=AscendancyDruid1Notable3|format=tablerow}} || {{n/a}} || Life and Mana Regeneration Rate
|-
{{psl|id=AscendancyDruid1Notable5|format=tablerow}} || {{n/a}} || Spell Damage
|-
{{psl|id=AscendancyDruid1Notable2|format=tablerow}} || {{n/a}} || Passive Point
|-
{{psl|id=AscendancyDruid1Notable1|format=tablerow}} || The Unseen Path || Passive Point
|}

### Minor skills
Oracle has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Oracle"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Harmony Within Ascendancy Passive Skill now also grants 50% increased Cost Efficiency of Skills used by Totems.
* The Inevitable Critical Hits granted by the Forced Outcome Notable now have 50% less Critical Damage Bonus per missed Critical Hit (previously 30%).
* The First Sting Notable Passive Skill revealed by The Unseen Path now grants 50% chance to Poison against non-Poisoned enemies (previously 30%), and now grants 30% increased Magnitude of Poison you inflict on targets that are not poisoned (previously 80%).
}}
{{Version history table row|0.5.0|
* Align Fate (granted by the Oracle's Fateful Vision Notable Passive): Now has "Modifiers to Cooldown Recovery Rate also apply to visage appearance frequency".
* Minions affected by Last Gasp Support or Tecrod's Revenge Lineage Support and Totems affected by the Unnamed Heartwood Oracle Notable Passive Skill can no longer die during the effect from taking further damage exceeding their Maximum Life.
}}
{{Version history table row|0.4.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Characters}}
