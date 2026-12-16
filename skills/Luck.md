# Luck
source: https://www.poe2wiki.net/wiki/Luck
last_edit: 2026-05-18T07:34:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics, Item tables without results, Pages with broken skill links

Lucky
Unlucky
.]]

Luck is a mechanic that rolls an outcome or a number in a range twice, with Lucky rolls applying the best result, and Unlucky rolls applying the worst result. 

Modifiers that specify Damage or when Damaging and luck refer specifically to damage ranges after any increased/more modifiers (or "tooltip damage range"), not to the base damage of the weapon/skill. These stats do not affect other mechanics like chance to hit/accuracy or critical hit chance. Additionally, these stats only apply to hit damage, and have no effect on the damage roll of damage over time from damaging ailments, which roll entirely independently of the hit damage's roll.

Lucky and Unlucky modifiers affecting the same stat or mechanic will cancel each other out. 

## Binary Rolls
A binary roll applies to something with only two choices such as chance of hitting, critical strikes, or chance of blocking. The Lucky or Unlucky chance can be calculated from your original chance with the following formulas:

For example, the lucky critical strike chance for a critical strike chance of 40% could be calculated as follows:

So a crit chance of 40% will give a lucky crit chance of 64%.

| + Lucky/unlucky effect on binary rolls

| Original chance!! Lucky chance !! Unlucky chance

| 10% || 19% || 1%

| 25%|| 43.75% || 6.25%

| 50% || 75% || 25%

| 75%|| 93.75% || 56.25%

| 90% || 99% || 81%

Note that if a roll has 0% or 100% chance, lucky and unlucky will have no effect.

### Lucky Damage
Without luck, the average or expected value for a damage roll is . 

A lucky roll has expected value . 

The extra damage luck adds is a sixth of the range, or . 

The average damage is effectively nudged closer toward the max damage, and further from the minimum damage. This means that the larger the range, the more effect luck will have.

Example 1:
 You use an attack with a damage range of 600-800, for an average of .
 The range, or difference between minimum and maximum, is .
 The bonus damage will be  so your new average damage is 
 To calculate how much more damage this is,  which means a 4.7% increase.

You can calculate how much more damage lucky will provide as a percentage directly as .

Example 2: 
 You use a spell with a damage range of 100-1000, for an average of  and range of .
 Adding lucky will give  more damage.

If your minimum damage is 0 this gives a 33% more multiplier. As the minimum damage increases this scales down to a 0% more multiplier when the minimum damage equals the maximum.

### Unlucky Damage
Unlucky damage nudges the damage the opposite way, giving an expected value , which has subtracted a sixth of the range from the original average.

Making damage unlucky will give a less damage multiplier equal to the more damage multiplier that lucky would give, so the same formula as above can be used.

## Bifurcated Critical Hits
If a skill were to have both Bifurcated Critical Hits and Lucky/Unlucky critical hit chance, each roll for Bifurcated Critical Hits will use the lucky/unlucky values for critical hit chance first.

### Unique items
The following unique items are related to Luck:

### Passive skills
The following passive skills are related to Luck:

### Ascendancy passive skills
The following Ascendancy passive skills are related to Luck:

### Keystone passive skills
The following keystone passive skills are related to Luck:

## Related modifiers
The following modifiers are related to Luck:
