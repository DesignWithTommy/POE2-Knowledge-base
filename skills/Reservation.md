# Reservation
source: https://www.poe2wiki.net/wiki/Reservation
last_edit: 2025-12-22T15:21:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Pages with broken skill links, Resources

{{Keyword infobox|Reservation}}
Reservation is a method of using a resource, typically spirit, to pay for a persistent effect, such as maintaining a permanent minion or buff. 

## Mechanics
When a resource is reserved, the reserved amount cannot be recovered, used to pay costs or as a defence, or otherwise provide its original function. 

Reservation does not affect the maximum value of a resource, though it does affect the unreserved maximum value. A resource which is being reserved cannot be "full" (e.g. Full Life) unless the threshold is lowered below 100% of maximum resource (e.g. Idle Hands). Leech is removed by default once a resource is filled to its unreserved maximum; this is not the same as being at "Full Resource".

Persistent reservation effects do not deactivate on death.

## Life Reservation
Example sources of life reservation can be found within the witch's Infernalist ascendancy.

## Reservation efficiency
Reservation Efficiency is a modifier that affects the spirit reservation of spirit gems and some granted skills. All sources of #% increased/reduced Reservation Efficiency modifiers are summed before being applied to the calculation. It uses the following formula:

{{math|formula= 
\text {Resource Reserved} = \dfrac \text {Base Reservation} {1\ + \dfrac \text {Total Reservation Efficiency} {100}\ }
}}

{| class="wikitable"
|+ Example Reservations
|-
! Increased Reservation Efficiency !! 0% !! 25% !! 50% !! 75%!!100%!!150%!!200%
|-
| 30 Spirit || 30 || 24 || 20 || 18 || 15 || 12 || 10
|-
| 60 Spirit  || 60 || 48 || 40 || 35 || 30 || 24 || 20
|-
| 100 Spirit  || 100 || 80 || 67 || 58 || 50 || 40 || 34
|}

Reservation multipliers such as those granted by Matsya are multiplicative with Reservation Efficiency. Modifiers to cost do not have any effect on reservation.

A reduced reservation efficiency of 100% or higher would cause skills to have infinite reservation, making the player unable to use any reservation skills.

Reservation Efficiency does not affect reservation effects that do not come from a skill, such as Widow's Reign and Blood Price.

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%reserv%"
  AND items.stat_text NOT LIKE "%unreserved%"
|level=1
|stat=1
|large=1
}}

## Related passive skills
The following passive skills are related to reservation:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%reserv%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%reserv%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to reservation:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%reserv%"
}}

### Keystones
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%reserv%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* (Passive tree) sources of reduced Reservation of Skills instead now grant increased Reservation Efficiency.
}}
{{Version history table row|0.1.0d|
* Updated art for Reserved Life and Mana.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
