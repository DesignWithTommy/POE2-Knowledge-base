# Smith of Kitava
source: https://www.poe2wiki.net/wiki/Smith_of_Kitava
last_edit: 2026-12-10T13:26:05Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Ascendancy classes, Warrior ascendancy classes

{{Ascendancy class
|name = Warrior3
|flavour_text = You hunger for power, and by force of arms, you will take it.
}}

Smith of Kitava is an Ascendancy class for the Warrior.

## Overview
The Smith of Kitava has honed his blacksmithing with the power of the god Kitava. He can make his weapon more lethal by forging it into an ally with Manifest Weapon, prepping it with Temper Weapon to give it explosive hits, or make it unleash fire spells on hit with Heat of the Forge. The Smith of Kitava can scale elemental resistances effectively thanks to Coal Stoker and Forged in Flame, by having fire resistance scale his cold and lightning resistances as well. With Smith's Masterwork, he can spend passive points to add powerful mods of his choosing to a Normal body armour.

## Passive skills
### Notable skills
Smith of Kitava has the following notable passive skills:

{| class="wikitable sortable" style="text-align: center;"
! Skill !! class="unsortable" | Modifiers !! Prerequisite !! Preceding Passive
|-
{{psl|id=AscendancyWarrior3Notable1|format=tablerow}} || {{n/a}} || Fire Damage
|-
{{psl|id=AscendancyWarrior3Notable4|format=tablerow}} || {{n/a}} || Fire Resistance
|-
{{psl|id=AscendancyWarrior3Notable5|format=tablerow}} || Coal Stoker || Fire Resistance
|-
{{psl|id=AscendancyWarrior3Notable3|format=tablerow}} || {{n/a}} || Melee Damage
|-
{{psl|id=AscendancyWarrior3Notable2|format=tablerow}} || {{n/a}} || Strength
|-
{{psl|id=AscendancyWarrior3Notable6_0|format=tablerow}} || {{n/a}} || {{n/a}}
|}

### Smith's Masterwork passives
Smith's Masterwork is free to allocate, and each of the following passives only costs 1 ascendancy passive skill point.

{| class="wikitable sortable" style="text-align: center;"
! Skill !! class="unsortable" | Modifiers
|-
{{psl|id=AscendancyWarrior3Notable6_11|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_10|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_6|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_7|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_9|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_8|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_12_|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_4_|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_5|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_1|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_2|format=tablerow}}
|-
{{psl|id=AscendancyWarrior3Notable6_3|format=tablerow}}
|}

### Minor skills
Smith of Kitava has the following minor passive skills:

{{Query ascendancy passive skills
|ascendancy=0
|where=
  passive_skills.ascendancy_class = "Smith of Kitava"
  AND passive_skills.is_notable=0
  AND passive_skills.id NOT LIKE "%Notable%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Fire Spell on Hit Skill granted by Heat of the Forge Ascendancy Passive Skill now grants socketed skills 20–400% increased Damage at levels 1-20. Quality now grants 0-30% increased Energy gained (previously 0-15%).
* Weapons manifested by Manifest Weapon from the Living Weapon Ascendancy Passive Skill have been forged anew, and now deal 50% more damage.
}}
{{Version history table row|0.4.0|
* Each Notable connected to the Smith's Masterwork Notable now grants +200 to Armour in addition to its other bonuses.
* Padded Plates has been removed.
* Lead Lining has been removed.
* Heavy Bracing has been removed.
* Added Kitavan Imprint in place of Padded Plates, which causes your Body Armour to grant 60% increased Glory Generation.
* Added Spiked Plates in place of Lead Lining, which causes your Body Armour to grant 100% increased Thorns Damage.
* Added Tribute to Utula in place of Heavy Bracing, which causes your Body Armour to grant 30% increased Spirit.
* Internal Layer now reduces Critical Damage taken by 100% (previously 50%).
* Heatproofing now causes your Body Armour to grant the bonus of being Unaffected by all Damaging Ailments (previously just ignite).
* The {{sl|Fire Spell on Melee Hit}} Skill granted by Heat of the Forge on Smith of Kitava now costs no mana when triggering Socketed Spells. It also now gains 10% increased Damage per Level, up to 200% increased Damage at gem level 20.
* The {{sl|Temper Weapon}} Skill granted by Against the Anvil on Smith of Kitava now costs no mana. The Combust triggered by it's Empowered Attacks now deal 25% more Damage at all Levels and has a base radius of 3 Metres (previously 2.5 metres).
* The {{sl|Manifest Weapon}} Skill granted by Living Weapon on Smith of Kitava now changes target less frequently, and thus spends more time actively attacking. Additionally:
** As a Mace, now has a cooldown of 6 seconds (from 10 seconds) for its Slam Skill.
** As a Quarterstaff, now has a cooldown of 6 seconds (from 10 seconds) on its Sweep Skill.
** As a Spear, fixed a bug where the damage dealt while it was Dashing towards enemies didn't cover the full distance of the Dash.

}}
{{Version history table row|0.3.0|
* The Flowing Metal Notable Passive Skill now causes Body Armour to grant 50% of Armour to also applies to Elemental Damage from Hits (previously caused Body Armour to grant +5% to Maximum Fire Resistance).
* The Leather Bindings Notable Passive Skill now causes Body Armour to grant regenerate 3% of maximum Life per second (previously 5%).
* The Manifest Weapon Skill granted by the Living Weapon Notable Passive Skill no longer grants Minions from this Skill have 1% increased Accuracy Rating per 3 of your Dexterity. Instead, Minions from this Skill now have 1% increased Attack Speed per 3 of your Dexterity.
* The small Passive Skills providing Fire Resistance now have values of 8% (previously 15%).
* The small Passive Skill prior to Living Weapon now grants 5% increased Strength, instead of Minions deal 20% increased Damage.
}}
{{Version history table row|0.2.0f|
* Fixed a bug where the Smith's Masterwork Ascendancy Notable Passive Skill had a refund cost.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
* (Hotfix 4) Fixed an issue where the Smith of Kitava Ascendancy could not be selected. You will need to relaunch your client to receive this fix.
}}
{{Version history table end}}

{{Navbox Characters}}
