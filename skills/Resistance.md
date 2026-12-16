# Resistance
source: https://www.poe2wiki.net/wiki/Resistance
last_edit: 2026-12-10T01:57:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Pages with broken skill links

Resistances
MaximumResistances
OvercappedResist
Resistance is a form of damage reduction that reduces damage of a particular type by a percentage. Players and enemies all have a resistance stat to each of Fire, Cold, Lightning and Chaos damage, and these are raised or lowered independently. Increases to "Elemental Resistance" are applied to fire, cold and lightning but not chaos.

Resistance has a default value of 0, where it does not affect the damage taken. Maximum resistances are soft capped at 75% by default but can be increased to a hard cap of 90%. Resistance can go into the negatives, which increases damage taken.

Characters receive a -10% penalty to elemental resistance at the start of each new act after the first. By endgame, the cumulative penalty is -60% to all elemental resistances.

Honour Resistance is a stat used exclusively in Trial of the Sekhemas, and is calculated the same way.

### Calculation
* 

Example: being hit by 1000 fire damage, with a fire resistance of 30%, means you would take:

*  damage.

The higher your resistance gets, the more effective an increase in resistance feels in reducing damage taken. This makes increases to maximum resistance a particularly valuable stat. Going into the other direction however it means that loosing 10% resistance at a high resistance level will mean a more dramatic increase in damage taken than losing 10% resistance at low resistance levels.

Example:

* After increasing your resistance from 0% to 10 %, a hit with a 1000 base damage will deal  damage, which is equal to a 10% damage reduction being felt.

*In contrast, an increase from 60% elemental resistance ( damage) to 70% resistance ( damage), while still just subtracting another 100 damage from the initial hit, reduces the effective damage taken from 400 Damage at 60% to 300 Damage at 70%, meaning the felt reduction of damage is not 10%, but 25%.

### Elemental Exposure

Exposure is a debuff applied to the player or an enemy that reduces their elemental resistance (by default -30% for 4 seconds), which can result in negative resistance values.

### Curses

Elemental Weakness and Despair applies a curse debuff which lowers elemental or chaos resistance, respectively. Curses can stack with exposure and other debuffs that lower resistance, but there is a default curse limit of one. Note that debuffs from both exposure and curses affect uncapped resistance, regardless of maximum resistance. 

Example: A player with 150% uncapped fire resistance and a maximum resistance of 75% would have their effective resistance unchanged after being hit with with -40% from the flammability curse, since the remaining 110% is still enough to reach maximum resistance.

### Inverted resistance
Certain effects (e.g. Rakiata's Flow) treat resistance values as if it were inverted. This is equivalent to multiplying the target's resistance value by -1. For example, if a target had 60% fire resistance, it would be treated as having -60% fire resistance. Conversely, negative resistances will be inverted into positive resistances, which can result in damage loss.

### Resistance penetration

Having Penetration in a damage type reduces the effective resistance of enemies you damage with that type, thus increasing the damage they take. It stacks with exposure and curse debuffs, but is applied last and is only effective against positive resistances; it has no effect once the effective resistance is 0 or negative. In exchange, it affects both maximum resistance and uncapped resistance.

### Ignore resistance
Effects which cause damage to ignore enemy resistances will calculate damage as if the enemy had 0% of the ignored resistance, and ignores any further modifications to resistances. It does not affect the actual resistance, and does not interact with stats that care about the specific resistance value.

Effects which causes you to have no resistances (Ex. The Leviathan) have the same effect.

## Elemental resistance penalties
Elemental resistance penalties apply as the player progresses further into the game. During the campaign, each subsequent act imposes a greater penalty. During the interludes and endgame, resistance penalties are applied based on the area level.

| Point of progression !! Penalty

| Act 2 || &minus;10%

| Act 3 || &minus;20%

| Act 4 || &minus;30%

| Act 5 || &minus;40%

| Act 6 || &minus;50%

| Endgame || &minus;60%

## Quest rewards
The following quest rewards modify resistances:

| Source !! Location !! Effect

| Head of the Winter Wolf
(Beira of the Rotten Pack) || Clearfell (Act 1) || +10% to Cold Resistance

| Sisters of Garukhan || The Spires of Deshar (Act 2) || +10% to Lightning Resistance

| The Flame Core
(Blackjaw, the Remnant) || Jiquani's Machinarium (Act 3) || +10% to Fire Resistance

| Fire Tattoo of Ngamahu || Halls of the Dead (Act 4) || +5% to Fire Resistance

| Cold Tattoo of Tasalio || Halls of the Dead (Act 4) || +5% to Cold Resistance

| Lightning Tattoo of Tawhoa || Halls of the Dead (Act 4) || +5% to Lightning Resistance

## Skills
Skills that are related to resistances:

Skills that inflict exposure:

### Maximum resistance
The following unique items are associated with maximum resistances:

## Related passive skills
The following passive skills are related to resistances:

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:

### Ascendancy passive skills
The following Ascendancy passive skills are related to resistances:

### Keystones
The following Keystones are related to resistances:

## Version history

- 0.3.0: Resistance penalties after the end of Act 4 are applied based on area level instead of a constant penalty throughout the act.

- 0.1.0e: Maps no longer have additional elemental resistance penalties inherently applied at Tier 6 and Tier 11 or higher Maps. It is now consistent across all of the Endgame.

- 0.1.0: Introduced to the game.
