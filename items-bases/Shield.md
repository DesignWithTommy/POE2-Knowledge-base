# Shield
source: https://www.poe2wiki.net/wiki/Shield
last_edit: 2026-12-11T11:42:11Z
categories: Armours, Item classes, Off-hands, Shields

{{Keyword infobox|Shield}}
A shield is an item class of off-hand equipment that counts as both armour and off-hand equipment. They provide base defences based on their attribute alignment and a chance to block. Shields come with a skill that granting the user an active block mechanic. Shields also have a hidden movement speed penalty based on its type.

__TOC__

## Types of shields
{{Keyword infobox|ArmouredShield}}
{{Keyword infobox|Buckler}}
There are 2 main categories of shields:
* Armoured Shields, which provide Armour or Armour-hybrid defences
** Tower Shields are pure-Strength shields that provide Armour, and grant the Raise Shield skill; the Shield Bash from Raise Shield inflicts Daze
** Crest Shields are Strength/Intelligence hybrid shields that provide Armour and Energy Shield, and grant the Raise Shield skill
** Targes are Strength/Dexterity hybrid shields that provide Armour and Evasion, and grant the Parry skill
* Bucklers, Dexterity-aligned shields that provide Evasion and grants the Parry skill

{| class="wikitable"
!Category
!Name
!Inherent skill

!Attribute(s)
!Defence(s)
!Movement speed penalty
!Notes
|-
|rowspan="3" | Armoured Shields || Tower Shield || rowspan="2" | {{sl|Raise Shield}} ||  || Armour || -3% || Shield Bash inflicts Daze
|-
|Crest Shield ||  || Armour/Energy Shield || -1.5% || 
|-
|Targe || rowspan="2" |  {{sl|Parry}} ||  || Armour/Evasion || -1.5% || 
|-
|Buckler || Buckler ||  || Evasion || 0% ||
|}

For intelligence-only off-hand see Focus.

## List of shields
{{main|List of shields}}
{{:List of shields}}

### Unique shields
{{main|List of unique shields}}

## Skill gems usable with shields
{{main|List of skill gems usable with shields}}
{{:List of skill gems usable with shields}}

## Passive skills
There are passive skills that grant bonuses related to shields.
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%shield%"
  AND passive_skill_stats.id NOT LIKE "%energy_shield%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Targes now grant Parry instead of Raise Shield.
* Shields have been split into three different item classes: Tower Shields, Crest Shields, and Targes. All three, as well as Bucklers, are still considered Shields. Existing items have been updated to their new respective item class.
}}
{{Version history table row|0.3.0|
* Reduced the number of increased Block Chance modifiers on Shields from 7 to 3. The highest tier modifier now has up to 30% increased Block Chance (previously 81%). These changes do not affect existing items.
* The Corruption Implicit on Shields is now 10-15% increased Block Chance (previously 30-40%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Armours}}
{{Navbox Off-hands}}
{{Navbox Items}}

{{sister|poewiki}}
