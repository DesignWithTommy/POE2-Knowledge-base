# Accuracy
source: https://www.poe2wiki.net/wiki/Accuracy
last_edit: 2026-12-10T20:18:25Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Combat mechanics, Item tables without results, Pages with broken skill links

Accuracy
Accuracy is used to hit a target with an attack, and is checked against the target's Evasion to determine that chance. Accuracy is also used to check against Deflection chance.

Player characters inherently gain 6 base accuracy per level, and 6 base accuracy for each point of dexterity.

## Mechanics
Accuracy is weighed against the target's evasion when determining if an attack hits or misses according to:

Chance to hit can not be lower than 5% but can reach 100%. The Amazon's Critical Strike notable allows chance to hit to exceed 100%. Due to the accuracy formula, the highest possible chance to hit you can have is 125%.

* Effects that state Can't be Evaded or Always Hit (e.g. Killing Palm) will raise the chance to hit to 100%, ignoring all accuracy and evasion stats of the attacker and defender respectively.
* Cannot Evade (e.g. Bramblejack) does the same, in reverse; all skills against the subject will hit regardless of accuracy. 

Spell do not benefit from accuracy. Player minions do not require accuracy and their attacks will always hit.

### Accuracy penalty
Player attacks incur an accuracy penalty based on distance from the origin of the damage to the target, with no penalty for targets within 2 metres and increasing linearly to a maximum penalty of 90% less Accuracy for targets further than 9 metres away.

Enemies do not have an accuracy penalty, but can be given one with Tactician's Stay Light, Use Cover or Vigilant View.

### Blind
Blind is a debuff that reduces the target's Evasion and Accuracy by 20% and lowers their vision radius to minimum.

## Related unique Items
+x to Accuracy Rating 

+x% increased/reduced Accuracy Rating 
items.stat_text LIKE "%reduced%Accuracy%Rating%"

## Related passive skills
The following passive skills are related to accuracy:

### Ascendancy passive skills
The following Ascendancy passive skills are related to accuracy:

### Keystones
The following Keystones are related to accuracy:

## Version history

- 0.3.0: Players now gain +6 to Accuracy Rating per Level (previously +3), and each point of Dexterity now grants +6 to Accuracy Rating (previously +5).; The Accuracy Falloff penalty now linearly interpolates from 2 metres down to 9 metres. The maximum penalty being 90% less Accuracy Rating at distances of 9 metres or further. Previously there was no maximum and at 14 metres you had 100% less Accuracy Rating.; Player Minions now always Hit with their Attacks.; The Evasion formula has been adjusted to lower the percentage of hits that will be evaded by a given amount of evasion.

- 0.1.0: Introduced to the game.
