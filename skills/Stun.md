# Stun
source: https://www.poe2wiki.net/wiki/Stun
last_edit: 2026-08-06T03:08:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Combat mechanics, Pages with broken skill links

{{Keyword infobox|Stun}}

A Stun is an on-hit effect that causes the affected target to have their actions interrupted and be unable to act for a short period of time. Stun is separated into two types: Light Stun, which has a chance to briefly interrupt targets based on the damage, and Heavy Stun, which lasts longer and is accumulated on the target.

__TOC__

## Mechanics
### Light stun
{{Keyword infobox|LightStun}}
Hits have a chance to stun to apply a Light Stun based on their damage compared to the target's maximum life. The chance to apply Light Stun scales up to 100% chance for hits that deal 100% of the target's maximum life. Any chance below 15% is discarded. Blocked hits still have a chance to Light Stun. Light Stun lasts 0.53 seconds.

Players have 50% more Light Stun Threshold per time they were Light Stunned in the past 4 seconds.

### Heavy stun
{{Keyword infobox|HeavyStun}}
All non-Cold damage from a hit adds Heavy Stun buildup to the hit's target, based on the damage of the hit, including blocked hits. Enemy's Heavy Stun buildup can be seen as a bar under their Life bar. Heavy Stun buildup decreases over time if the target has not had any Heavy Stun buildup applied to them for a certain period of time, or rapidly after a Heavy Stun animation finishes.

* Cold damage cannot build up Heavy Stun (it applies Chill and build up Freeze instead).

* Physical damage, and player (but not monster) Melee Damage, each cause 50% more Heavy Stun buildup. For players, these bonuses are multiplicative with each other (for a combined 125% more Heavy Stun buildup).

When a target's Heavy Stun threshold is reached (when a target's Stun buildup is filled), it goes into a longer stun animation; the duration of the heavy stun depends on the specific monster. The Duration of an inflicted Stun is based on the Damage dealt by the Hit relative to the target's Stun Threshold, with higher Damage Hits resulting in longer Stuns. Heavy Stunned targets are considered to be Immobilised. Heavy Stun buildup cannot occur while the target is Heavy Stunned or while Heavy Stun buildup empties after a Heavy Stun animation finishes. After inflicting a Heavy Stun, it becomes harder to apply more Heavy Stun to the target.

Player minions cannot be Heavy Stunned unless otherwise specified.

#### Player heavy stun
Players cannot be directly Heavy Stunned unless otherwise specified. 

Player Heavy Stun can accumulate while active blocking (Raise Shield and Parry) or riding a mount (Rhoa Mount). They can also receive a Heavy Stun if they receive a hit while sprinting. Player Heavy Stun lasts 3 seconds. Players cannot evade or block while Heavy Stunned.

### Interaction with damage types
Physical damage and melee hits are more effective at applying stun.

For players, both physical damage and melee hits have 50% more chance to apply Light Stun and 50% more Heavy Stun buildup. These bonuses are multiplicative, meaning a physical melee hit is 125% more effective at stunning than damage types of neither.

For monsters, melee attacks have 33% more Light Stun chance and Heavy Stun buildup, and physical damage has 100% more. These bonuses are also multiplicative, meaning monster melee physical hits have 166% more chance to stun than hits of neither.

### Stun threshold
Stun threshold modifies the amount of stun buildup needed to inflict a stun. Increasing stun threshold reduces the chance of receiving a light stun and the amount of heavy stun accumulated, and vice versa.

Players have a base Stun Threshold value equal to their maximum life.

### Stun recovery
{{Keyword infobox|StunRecovery}}
Stun recovery increases the speed you recover from a stun, reducing the amount of time a stun leaves you unable to act.

## Related mechanics
### Primed for stun
Primed for Stun is active on targets that have a certain percentage of Heavy Stun built up. Normal enemies are Primed for Stun when they have at least 40% Heavy Stun buildup. Magic enemies are instead Primed at 50% buildup, Rare at 60%, and Unique at 70%.

### Crushing blows
Crushing Blows apply a Heavy Stun on enemies Primed for Stun.

### Daze
Daze is a debuff that causes hits on the target to apply 50% more Stun Buildup.

### Pinned
When a target becomes Pinned, it also receives a Light Stun.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%stun%" OR skill_gems.gem_description LIKE "%stun%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%stun%" OR skill_gems.gem_description LIKE "%stun%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%stun%" OR skill_gems.gem_description LIKE "%stun%")
}}

## Related unique items
List of unique items related to stunning:

{{Drop enabled unique item table
|where= items.stat_text LIKE "%stun%"
AND items.stat_text NOT LIKE "%stun threshold%"
  OR items.name = "Cadiro's Gambit"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Related to stun threshold
List of unique items related to stun threshold
{{Drop enabled unique item table
|where= items.stat_text LIKE "%stun threshold%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to freeze:
### Stun buildup
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%stun_multiplier_+%"
}}

### Player stun threshold
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%stun_threshold%"
  OR passive_skill_stats.id LIKE "%stun_and_ailment_threshold%"
}}

### Stun recovery
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%base_stun_recovery_+%"
}}

### Heavy stun (Offensive)
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%heavy_stun%"
  AND passive_skill_stats.id NOT LIKE "%heavy_stun_poise_decay_rate%"
  AND passive_skill_stats.id NOT LIKE "%if_been_heavy_stunned%"
}}

### Miscellany (Offensive)
{{Query base passive skills
|where= (passive_skill_stats.id LIKE "%stun%"
  AND passive_skill_stats.id NOT LIKE "%stun_multiplier_+%"
  AND passive_skill_stats.id NOT LIKE "%stun_threshold%"
  AND passive_skill_stats.id NOT LIKE "%stun_and_ailment_threshold%"
  AND passive_skill_stats.id NOT LIKE "%base_stun_recovery_+%"
  AND passive_skill_stats.id NOT LIKE "%heavy_stun%")
  AND (passive_skill_stats.id LIKE "%enemy_stunned%" OR passive_skill_stats.id LIKE "%stunned%enemy%" OR passive_skill_stats.id LIKE "%vs_stunned%")
}}

### Miscellany (Defensive)
{{Query base passive skills
|where= (passive_skill_stats.id LIKE "%stun%"
  AND passive_skill_stats.id NOT LIKE "%stun_multiplier_+%"
  AND passive_skill_stats.id NOT LIKE "%stun_threshold%"
  AND passive_skill_stats.id NOT LIKE "%stun_and_ailment_threshold%"
  AND passive_skill_stats.id NOT LIKE "%base_stun_recovery_+%"
  AND passive_skill_stats.id NOT LIKE "%heavy_stun%")
  AND NOT (passive_skill_stats.id LIKE "%enemy_stunned%" OR passive_skill_stats.id LIKE "%stunned%enemy%" OR passive_skill_stats.id LIKE "%vs_stunned%")
  OR passive_skill_stats.id LIKE "%heavy_stun_poise_decay_rate%"
  OR passive_skill_stats.id LIKE "%if_been_heavy_stunned%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%stun%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to stun:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%stun%"
  OR passive_skills.name = "Converging Paths"
}}

### Keystones
The following Keystones are related to stun:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%stun%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.1|
* Logging out and in again now preserves your heavy stun buildup. Logging out while heavy stunned will now restart the heavy stun animation when you log in again, unless you log into a different place to where you logged out.
}}
{{Version history table row|0.4.0|
* Sprinting no longer prevents heavy stun buildup decay.
}}
{{Version history table row|0.3.1|
* Reduced the Heavy Stun buildup a player gains when Parrying a hit by approximately 30%.
* Reduced the amount of Heavy Stun buildup applied by monsters at very low levels.
}}
{{Version history table row|0.3.0|
* Light stun chances of less than 15% are now treated as 0% (previously described as less than 10%, but actually less than 20% for monsters being stunned and less than 12% for players being stunned).
* Clarified on the Stun Keyword that Monster Melee Damage has 33% more Light Stun chance and Heavy Stun buildup, and Monster Physical Damage has 100% more Light Stun chance and Heavy Stun buildup. These bonuses are multiplicative with each other. Note this is purely a description change.
* Fixed a bug where the multipliers to Stun Buildup for physical damage and melee damage were additive with Stun Buildup multipliers instead of multiplicative.
}}
{{Version history table row|0.2.0f|
* Moderately reduced the capacity for monsters to Light Stun you especially towards Cruel and Endgame by lowering the amount of Stun-Damage they deal, and increasing the minimum they must deal to Light Stun you. Additionally, Elemental, Chaos and Ranged stun-damage has been penalised even further so you're less likely to get stunned by random stray projectiles and other things of the sort. These changes don't affect Light Stuns dealt by players.
}}
{{Version history table row|0.2.0e|
* The Jewel Modifier for additional Stun Threshold based on your maximum Energy Shield now rolls 5-15% (previously 5-10%). Existing items can be improved to the new ranges by using a Divine Orb.
* The Time-lost Jewel Modifier for additional Stun Threshold based on your maximum Energy Shield now rolls 1-2% (previously 1%). Existing items can be improved to the new ranges by using a Divine Orb.
}}
{{Version history table row|0.2.0|
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
* Players have 50% more Light Stun Threshold per time stunned in past 4 seconds (previously 25% more player Light Stun Threshold per time stunned in past 6 seconds).
* Your Heavy Stun bar now doesn't start emptying until the Heavy Stun animation has finished (instead of when the Heavy Stun animation starts).
* Heavy Stun duration on players is now 3 seconds (previously 1 second).
* Players cannot Block or Evade Hits while they are Heavy Stunned.
* Monsters now have higher Light Stun damage scaling with level. In the very early parts of the campaign there is no change, scaling to around twice as much light stun damage in the endgame.
* Magic enemies are now Primed for Stun when they have at least 50% Heavy Stun buildup, Rare at 60%, and Unique at 70% (previously 60%, 70%, and 80% respectively).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
