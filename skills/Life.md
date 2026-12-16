# Life
source: https://www.poe2wiki.net/wiki/Life
last_edit: 2026-09-25T20:42:17Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Pages with broken skill links, Resources

{{Tooltip info
| name                   = Life
| description            = Lost when you take damage of any Type.

If your Life falls to 0, you die.
}}
Life (also named Health or Hit Points) is the main health source of a character or monster and it decreases when receiving damage; when it reaches 0% the entity dies.

For characters it means that it must be resurrected in town or checkpoint, for monsters it means complete death and it can be only revived by other monsters, or by players as a minion.

Players can recover life by using life flask, gaining life regeneration from passive skills and equipment, or leeching life from enemies. Life is also fully restored upon entering a town or hideout.

__TOC__

## Mechanics
### Base stats
Life starts at 28 for level 1 characters, before factoring additional life from levels or Strength.

Characters gain +12 maximum Life per Player Level, +2 maximum Life per Strength.

### Losing Life points
There are a few different ways to lose life points. Certain mechanics applies or not depending on how life is lost.

* Life Loss
*: Life Loss is not damage, and can't be mitigated or redirected to other resources, such as Energy Shield. Life Loss is immediate and can kill you.

* Sacrificed life
*: Sacrificed Life is Life loss (not damage), but you cannot sacrifice your own Life if it would reduce it below 1 Life. You can sacrifice other's life below 1, for example with sacrificing Minion Life.

* Taking Damage
*: Damage is the process by which a player or monster's life or energy shield is reduced.
*: Damage is always one of 5 damage types: physical, chaos, fire, cold or lightning.
*: Damage can be mitigated or prevented by various defences.
*: Damage can be:
*:* Damage over time (DoT) refers to damage which happens gradually over a duration instead of all at once. 
*:* Hit damage is dealt instantaneously. Any damage that isn't damage over time is Hit damage.

### Life Recovery
There are multiple ways to recover life, modifiers to Life recovery applies to all of them:

* Life recovery from flask

* Life regeneration

* Life gained on an event (for example: on hit, on kill)

* Life leeched

* Life recouped

* Life recharge
{{Keyword infobox|LifeRecharge}}
: {{psl|q_where=passive_skills.id="passive_keystone_eternal_youth"}} and Tetzlapokal's Desire allows life to recharge after not taking damage to life for a period of time, much in the same way energy shield recharge works. Life recharges at a rate of 12.5% of Life per second with a delay of 4 seconds. Modifiers to energy shield recharge rate and delay will also affect life recharge.

### Low life
Players or Monsters are considered to be on low life if they are at 35% of maximum life or lower.

### Full life
The player is considered to be on full life if they are at 100% of maximum life or higher through overflow, unless life is being reserved. Life recovery effects are typically removed when the player reaches or is at full life.

## Related gems
### Full Life
{{Drop enabled gem table
|where= (items.stat_text LIKE "%full life%")
}}

### Low Life
{{Drop enabled gem table
|where= (items.stat_text LIKE "%low life%")
}}

## Related unique items
### Unique items related to low life
{{Drop enabled unique item table
|where= items.stat_text LIKE "%low life%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Unique items related to full life
{{Drop enabled unique item table
|where= items.stat_text LIKE "%full life%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
