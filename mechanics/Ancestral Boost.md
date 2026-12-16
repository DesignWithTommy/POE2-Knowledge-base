# Ancestral Boost
source: https://www.poe2wiki.net/wiki/Ancestral_Boost
last_edit: 2026-12-11T20:54:17Z
categories: Combat mechanics

{{Keyword infobox|AncestralBoost}}
{{Keyword infobox|AncestralBoostSpell}}

Ancestral Boost causes a compatible skill to be empowered with the spirit of the Karui ancestors. It is mostly exclusive to slam and strike skills, though it is possible for spells to be ancestrally boosted.

## Mechanics
Ancestrally boosted slams and spells gain 30% more damage and 25% increased area of effect. Visually, the skill will create jade spikes within its AoE.

Ancestrally boosted strikes summon 2 spirits that use the same skill after a small delay. They will attempt to prioritize attacking other enemies, but can hit the same target as the user's. Hits from ancestrally boosted strikes are considered to be coming from the user, dealing 50% of the skill's damage. These spirits cannot use conditional skills.

Channelling strike skills can be ancestrally boosted, lasting until the channel is released or the skill's sustain time limit.

Triggered skills cannot be ancestrally boosted.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.name = "Ancestral Cry"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%ancestral%"
}}

## Related passive skills
The following passive skills are related to ancestral boost:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%ancestral%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to ancestral boost:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%ancestral%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Spirit Strikes (such as those created by ancestrally boosted strikes) have been reworked in order to fix a number of bugs and allow them to be used in a greater variety of circumstances. Among other changes, they are now always created rather than requiring an enemy to target, and now attack shortly after the player rather than at the exact same time.
* Ancestrally boosted strikes now create 2 Ancestors with much improved behaviour across the game, often allowing you to hit the same target. Ancestors deal damage as if they were you, but deal 50% Less Damage.
* Channelled strike skills can now be Ancestrally Boosted. The spirit will channel the skill for as long as the player did, capped by the skill's sustain time for sustained skills.
* Skills with a usage condition (such as a Glory requirement) can no longer be used by the ancestral spirits from Ancestral Boost.
}}
{{Version history table row|0.5.0|
* Fixed a bug where passives that granted "Increased Area of Effect of Ancestrally Boosted Attacks" were actually multiplicative.
}}
{{Version history table row|0.3.0|
* Ancestrally Boosted Slams now have 25% increased Area of Effect (previously 20% increased). We've also fixed a bug where the Area of Effect bonus from Ancestral Boosted Slams was described as multiplicative (more) instead of additive (increased).
* Fixed a bug where multiple instances of Ancestral Boosting for a single Strike skill would add more and more additional additional targets.
}}
{{Version history table row|0.2.0|
* An Ancestrally Boosted Slam now has 30% more Damage and 20% more area of effect (previously 20% for both).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Fist of War Support}}
