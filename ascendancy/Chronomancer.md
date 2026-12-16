# Chronomancer
source: https://www.poe2wiki.net/wiki/Chronomancer
last_edit: 2026-12-10T04:11:54Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy classes, Sorceress ascendancy classes

{{Ascendancy class
|name = Sorceress2
|flavour_text = The tapestry of time is yours to weave; an element you alone may master.
}}

Chronomancer is an Ascendancy class for the Sorceress.

## Overview
The Chronomancer can manipulate time, gaining access to a variety of utility skills and other bonuses. She can refresh all cooldowns on command with Time Snap or stop all enemies in their tracks with Time Freeze. She can delay some damage taken with Phased Form and cast Temporal Rift to rewind her position and life, mana, and energy shield values back a few seconds while undoing any delayed damage, and Inevitable Agony applies a powerful damage amplification debuff that takes times to kick in. In addition, Quicksand Hourglass grants a fluctuating bonus to skill speed or area of effect, Now and Again grants a chance for her skills to repeat, and Apex of the Moment grants her a slowing aura.

## Passive skills
### Notable skills
Chronomancer has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
{{psl|id=AscendancySorceress2Notable4|format=tablerow}} || {{n/a}} || Buff Expiry Rate
|-
{{psl|id=AscendancySorceress2Notable1_|format=tablerow}} || Phased Form || Buff Expiry Rate
|-
{{psl|id=AscendancySorceress2Notable8|format=tablerow}} || {{n/a}} || Cast Speed and Area of Effect
|-
{{psl|id=AscendancySorceress2Notable3|format=tablerow}}|| {{n/a}} || Curse Delay
|-
{{psl|id=AscendancySorceress2Notable7|format=tablerow}} || {{n/a}} || Slow Effect
|-
{{psl|id=AscendancySorceress2Notable5|format=tablerow}} || {{n/a}} || Cooldown Recovery Rate
|-
{{psl|id=AscendancySorceress2Notable6|format=tablerow}}|| {{n/a}} || Cooldown Recovery Rate
|-
{{psl|id=AscendancySorceress2Notable2|format=tablerow}} || Unbound Encore || Buff Expiry Rate
|}

### Minor skills
Chronomancer has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Chronomancer"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* The Rapid River Notable Passive Skill has been removed, its position has been taken by Now and Again.
* The Now and Again Notable Passive Skill has been reworked, It now grants Cascadable Spells have a 20% chance to Echo, and Repeatable Spells have a 20% chance to Repeat.
* The Unbound Encore Notable Passive Skill has taken the previous position of Now and Again.
* The Ultimate Command Notable Passive Skill now requires Unbound Encore.
* Added the new Phased Form Notable Passive Skill, preceding Footprints in the Sand. Phased Form grants take 30% less Damage, and 4 seconds after being Damaged by an Enemy Hit, take Damage equal to 30% of that Hit's Damage.
* The Temporal Rift Skill granted by the Footprints in the Sand Notable Passive Skill has been updated. It now has a cast time of 0.1 seconds (previously 0.5), and now also removes delayed damage from Phased Form.
* The Inevitable Agony Skill granted by the Inevitability Notable Passive Skill has been reworked. It is no longer a Curse, and has a 2 second Cooldown. The Debuff is now a Life Loss effect instead of secondary hit damage, and the Debuff amount is now displayed on static health bars. The Debuff also now instantly Culls enemies when total Life Loss reaches Culling Strike Threshold. Now grants Debuffed targets lose life equal to 25% of Hit Damage dealt to them while Debuffed (previously 50%). Enemy Curse Effectiveness no longer applies to this Skill, meaning Unique Enemies have the same effectiveness as previously, while other Enemies have less. Debuff duration is now 12 seconds (previously 6-8.6 seconds). Quality now grants +0-0.5 Metres to initial cast radius (previously Curse zone erupts after 0-10% reduced delay). The Skill has also received new visual effects.
* The Sands of Time Buff granted by the Quicksand Hourglass Notable Passive Skill now grants 1-60% increased Skill Speed (previously Cast Speed), and has also has new visual effects.
}}
{{Version history table row|0.4.0|
* Inevitable Agony granted by Inevitability has been updated:
** Now ignores the Curse Limit.
** Now causes Cursed Targets to take 50% of Hit Damage dealt to them while Cursed again when Curse expires (previously 20% at Gem level 1, scaling to 33% by Gem level 20).
}}
{{Version history table row|0.3.0|
* The Flood of Echoes Notable Passive Skill has been renamed to Inevitability. It no longer grants the Unleash Skill. It instead now grants the new skill Inevitable Agony, which Curses all targets in an area after a short delay, causing a portion of Damage they take from Hits to be stored in the Curse debuff. When the debuff's duration expires, they take that stored damage again, all at once.
* The Quicksand Hourglass Notable Passive Skill no longer grants Every 10 seconds gain 50% more Cast Speed for 5 seconds. Instead, it now grants Sands of Time, which grants 60% Cast Speed, scaling down to 1% over 10 seconds at which point it will then scale back up to 60%. Sands of Time also grants 1% increased Area of Effect, scaling up to 60% over 10 seconds, at which point it will then scale back down to 1%.
}}
{{Version history table row|0.2.0|
* The Circular Heartbeat Ascendancy Passive Skill has been removed. Rapid River no longer has a prerequisite.
* Added a new Flood of Echoes Ascendancy Passive Skill that grants the Unleash Skill.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Characters}}
