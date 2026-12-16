# Parry
source: https://www.poe2wiki.net/wiki/Parry
last_edit: 2026-12-12T16:13:35Z
categories: Articles with missing files, Item granted skills, Pages with broken skill links

{{Keyword infobox|Parry}}
Parry is a channelling skill that causes the user to hold out their weapon of off-hand in front of them to block incoming attacks. After blocking a hit, the user will retaliate back with a swipe, hitting the attacker and enemies in front of the user, dealing physical damage and applying the Parried debuff, which causes them to take more damage from attacks and prevents evasion.

Parry is granted by bucklers and targes, as well as certain two-handed sword and dagger base types as an inherent skill. It is also granted while dual wielding one-handed swords. 

## Sources
{| class="wikitable sortable"
|+ Default attacks
|-
! Equipment !! Skill
|-
| Bucklers
Targes || Parry (shield)
|-
| Dual-wield swords || Parry (dual wield)
|-
| Flourished Longsword
Balanced Longsword || Parry (two hand sword)
|-
| Parrying Dagger || Parry (dagger)
|}

The dual wield version is granted while you have a one-handed sword in the off-hand. Two-handed swords will not grant Parry if it is equipped in the off-hand (via {{psl|Giant's Blood}} or The Bringer of Rain).

## Skill functions and interactions
The user holds their weapon or off-hand in front while holding this skill to maintain an "Active Block" state. While channelling Parry the character moves at 25% of their original speed. Parry functions as a directional 100% chance to block strikes and projectiles from enemies in front of the character and within parry range (1 metre for strikes and 1.5 metres for projectiles by default). All effects related to block will trigger when a hit is blocked by Parry.

Passive block chance still applies while using Parry for any hits not parried. Parry grants immunity to Light Stun while active.

The counterattack from Parry will always hit the enemy that triggered it, regardless of distance.

### Player Heavy Stun
Blocking hits with Parry builds up the Player Heavy Stun gauge. The amount the bar fills is relative to damage and stun value of the hits. If the bar is fully filled, the player is inflicted with a Heavy Stun. Increasing the stun threshold of the character will reduce the amount the bar fills during Active Block. After not actively blocking for 2 seconds, the Stun bar will begin to passively empty itself.

Hits you block with Active Block cannot be evaded, but they will still roll for Evasion. If successful, the blocked hit will not build up any Player Heavy Stun.

### Parried
{{Keyword infobox|ParriedDebuff}}
Parry's retaliatory sweep applies the Parried debuff to enemies hit, which lasts 2 seconds. The debuff applies 50% more Attack Damage taken and prevents afflicted targets from evading attacks.

## Related items
### Gems
The following gems are related to Parry:
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.name != "Parry" AND (items.class_id="Active Skill Gem" OR items.class_id="Support Skill Gem") AND (items.stat_text LIKE "%parr%" OR skill_gems.gem_description LIKE "%parr%")
}}

### Unique items
{{Drop enabled unique item table
|where = items.explicit_stat_text LIKE "%parr%"
|large=1
|level=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=
  passive_skills.stat_text LIKE "%parr%"
}}

### Keystones
The following Keystones are related to parry:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%parr%"
}}

## See also
* {{sl|Raise Shield}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now scales with levels, and deals 65-171% damage at Gem levels 1-20 (previously 65% at all levels).
* Now gains Added Physical Damage based on Equipped Shield's Armour and Evasion Rating (previously was based only on Evasion Rating).
}}
{{Version history table row|0.5.0|
* Parry, Shield Block and Resonating Shield no longer delay Heavy Stun buildup from decaying longer than expected.
* Area of Effect has been changed to more closely match it's animation. No longer has bonus Attack Distance.
* Fixed an issue where Parry's description did not state that all hits can be parried, instead just mentioning strikes and projectiles.
* Fixed a bug where Blink, Parry and Raise Shield were not counted as Skill uses. This also fixes a bug where using Parry or Raise Shield did not count as Channelling.
}}
{{Version history table row|0.4.0|
* When Parrying, you now hit all enemies in an area in front of you, in addition to the enemy who instigated the Parry.
* Parry now always hits the enemy you parried, regardless of distance.
}}
{{Version history table row|0.3.1|
* Made improvements to Parry's behaviour to reduce the number of times it looks like a hit should be Parried but isn't.
* Reduced the Heavy Stun buildup a player gains when Parrying a hit by approximately 30%.
}}
{{Version history table row|0.3.0|
* Monsters have 30% more Stun Buildup against players who have their Shield Raised, and ~12% more Stun Buildup vs players who are Parrying.
* Blocking is no longer limited to Strikes and Projectiles by default. All hits that are not specifically unblockable (with the red flash) can be blocked.
* Raise Shield and Parry now require you to face the enemy that is hitting you, rather than the direction from which the hit originates. Some monster skills for which directionality is unclear have been changed to be blockable from any direction using these skills.
}}
{{Version history table row|0.2.0e|
* Parried enemies can no longer evade your attacks.
* Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.
* Players can no longer be light stunned while their shield is raised.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
* Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.
}}
{{Version history table end}}

## References
{{reflist|refs=

}}

{{Navbox Skills}}
