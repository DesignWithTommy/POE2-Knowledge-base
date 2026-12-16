# Infernalist
source: https://www.poe2wiki.net/wiki/Infernalist
last_edit: 2026-12-12T18:56:06Z
categories: Ascendancy classes, Witch ascendancy classes

{{Ascendancy class
|name = Witch1
|flavour_text = You seek power at any cost... and there is no price too high to pay.
}}

Infernalist is an Ascendancy class for the Witch.

## Overview
The Infernalist calls upon demonic powers and allies from beyond the realm to wield great power. Pyromantic Pact greatly increases her spell's mana cost in exchange for dealing extra fire damage. She can command Infernal Hounds that burn away nearby foes and be commanded to detonate themselves, or call upon a Demon Magus that casts socketed spells using your mana. Altered Flesh grants damage taken conversion and opens up three contracts with Beidat, reserving a third of your life in exchange for more Mana, Energy shield, or Spirit based on maximum Life. She can also form a Covenant with one of the Demon Lords that drains life, mana, or energy shield to empower you and your allies standing within them. The Infernalist can even shapeshift into a demon herself with Demonic Possession, amplifying her spellcasting power at the cost of ramping life degeneration. 

## Passive skills
### Notable skills
Infernalist has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! colspan=2 | Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable4|format=tablerow}} || {{n/a}} || Life
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable1|format=tablerow}}|| Altered Flesh || Life
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable2|format=tablerow}} || Altered Flesh || Life
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable3|format=tablerow}}|| Altered Flesh || Life
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable5|format=tablerow}} || {{n/a}} || Spell Damage
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable6|format=tablerow}} || Demonic Possession || Spell Damage
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable10|format=tablerow}} || {{n/a}} || Minion Life
|-
|colspan=2| Loyal Pack || Summon 2 additional Infernal Hounds || Loyal Hellhound || Minion Life
|-
|colspan=2| Vassal of K'Tash || Grants skill: Demon Magus || {{n/a}} || Minion Damage
|-
|colspan=2 {{psl|id=AscendancyWitch1Notable7|format=tablerow}} || {{n/a}} || Mana
|-
| rowspan=3 | Infernal Covenant || Surrender to Beidat || Grants skill: Covenant of Beidat || rowspan=3 | — || rowspan=3 | Cooldown Recovery Rate
|-
| Surrender to Ghorr || Grants skill: Covenant of Ghorr
|-
| Surrender to K'Tash || Grants skill: Covenant of K'Tash
|}

### Minor skills
Infernalist has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Infernalist"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Pyromantic Pact Ascendancy Passive Skill has been reworked, it now grants the Pyromantic Pact Skill, and Gain 5% of Damage as Extra Fire Damage. The Skill causes your Non-Channelling Spells to cost additional Mana based on your maximum Mana and deal extra Fire damage based on your current Mana, both doubled while you have High Mana.
* The Summoned Infernal Hound granted by the Loyal Hellhound Ascendancy Passive Skill is no longer considered a Companion, and now has a Command Skill to Command the Minion to charge at a target and explode dealing Fire damage.
* Added a new Ascendancy Passive Skill, Loyal Pack, which grants Summon 2 additional Infernal Hounds. This requires Loyal Hellhound to allocate.
* Added a new Ascendancy Passive Skill, Vassal of K'Tash, which grants the Summon Demon Magus Skill. This Skill Summons a Reviving Demon Magus which casts socketed Spells.
* Added a new multi-choice Ascendancy Passive Skill, Infernal Covenant. These Covenant Skills are area Buffs which consume a percentage of a resource to Buff you and Allies in the area. The available choices are:
** Grants Skill: Covenant of Beidat. Forms a Covenant of Beidat, draining your Mana while active and sacrificing all your Undead Minions on Cast to grant you Tribute of Beidat. You and Allies deal more Spell Damage and recover Mana on Kill while within the Covenant.
** Grants Skill: Covenant of Ghorr. Forms a Covenant of Ghorr that drains your Life while active to create a Swarm of Withering Bloatflies every few seconds. You and Allies deal more Damage over Time and recover Life on Kill while within the Covenant.
** Grants Skill: Covenant of K'Tash. Forms a Covenant of K'Tash that drains your Energy Shield and interrupts Energy Shield Recharge while it is active. You and Allies have more Minion Damage and recover Energy Shield on Kill while within the Covenant. All Allied Minions within the Covenant gain a Soul when any Ally within the Covenant Kills.
* The Beidat's Gaze, Beidat's Hand, and Beidat's Will Ascendancy Passive Skills each now reserve 33% of Maximum Life (previously 25%).
* The Altered Flesh Ascendancy Passive Skill now grants 15% of Physical Damage is taken as Fire Damage (previously 20% of Physical Damage is taken as Chaos Damage).
* The Bringer of Flame, Grinning Immolation and Seething Body Ascendancy Passive Skills have been removed.
}}
{{Version history table row|0.4.0|
* Seething Body no longer grants While on High Infernal Flame, you and Allies in your Presence Gain 50% of Damage as Fire Damage. Seething Body now grants Gain Elemental Archon when you cast a Spell while on High Infernal Flame. Elemental Archon does not expire while on High Infernal Flame. Lose Elemental Archon on reaching maximum Infernal Flame.
}}
{{Version history table row|0.3.1b|
* Fixed a bug where the Infernalist's Altered Flesh Skill did not display stats on the character sheet correctly.
}}
{{Version history table row|0.3.0|
* The Infernal Hound, granted by the Loyal Hellhound Notable Passive Skill, now Ignites Enemies within 2.5 metres (previously 1.5 metres).
* The Pyromantic Pact Notable Passive Skill now grants Infernal Flame equal to twice your Mana (previously equal to your Mana), but causes you to lose 25% of your Infernal Flame per second if you haven't gained any in the past 2 seconds (previously 50% per second).
* Demon Form, granted by the Demonic Possession Notable Passive Skill, no longer disables your weapons or has its own weapon set. It no longer grants level of all Spell Skills while in Demon Form, or increased Spell Damage per Demonflame. It now grants 3% more Spell Damage per Demonflame, and Quality now provides +0-10% increased Cast Speed while in Demon Form (previously had no Quality). Life Loss per second from Demonflame is now lower beyond Skill Gem 20.
}}
{{Version history table row|0.2.0|
* The small Mana Ascendancy Passive Skills now provide 3% increased maximum Mana (previously 4%).
* The Bringer of Flame Ascendancy Passive Skill now causes All Damage from you and Allies in your Presence to contribute to Ignite Chance and Magnitude, instead of providing "While not on Low Infernal Flame, all Damage from you and Allies in your Presence contributes to Ignite Chance and Magnitude". No longer requires Pyromantic Pact.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Characters}}
