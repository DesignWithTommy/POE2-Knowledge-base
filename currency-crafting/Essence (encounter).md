# Essence (encounter)
source: https://www.poe2wiki.net/wiki/Essence_%28encounter%29
last_edit: 2026-10-15T23:27:09Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Articles with unconfirmed statements, Encounters

{{Keyword infobox|Essence}}
{{for|the currency|Essence}}

Essences are a type of encounter found in both campaign (as early as Act 1 Hunting Grounds) and endgame maps. 

## Mechanics
Players may occasionally encounter several monsters frozen in crystallised corruption. This always consists of a single {{c|rare|rare}} monster and several normal minions. Clicking on the Essence monolith three times will free the monster, allowing it to fight the player.

The rare Essence monster inherits one or more Essence monster modifiers which correspond to the essences it holds. Once defeated, it will drop each of the listed essences.

Using a Vaal Orb on an imprisoned monster will corrupt it and modify the essences it's holding in unpredictable ways. Outcomes include:

*No change.
*Add an additional random essence.
*Reroll all essences, transforming them into the same tier of essences.
*Upgrade essences into their better versions and transform Perfect Essences into a Corrupted Essence.{{confirm}}
*Essence monsters are freed immediately

Note: If the result is an upgrade or reroll to another type, then Essence of the Abyss will be removed if present.{{bug}}

Essence encounters do not respawn if reset by character death.

## List of Essence monster modifiers
{| class="wikitable"
|+ List of Essence monster modifiers
|-
! Essence type !! Monster modifier description
|-
|Essence of Abrasion || Periodically drops a giant anchor from the sky
|-
|Essence of Alacrity || Periodically creates time traps on the ground that inflict Frozen for 2 seconds
|-
|Essence of Battle || Periodically fires a volley of spears towards the ground near the target
|-
|Essence of Command || 
|-
|Essence of Electricity || Periodically creates an expanding ring that explodes with lightning after a duration.
|-
|Essence of Enhancement || Periodically creates a ring of bone walls around the monster
|-
|Essence of Flames || Periodically creates several slow moving Burning Orbs that explode after a duration.
|-
|Essence of Grounding || Periodically creates an expanding ring that explodes with lightning after a duration
|-
|Essence of Haste || Periodically creates time traps on the ground that inflict Frozen for 2 seconds
|-
|Essence of Ice || Periodically creates two icy orbs that explode into projectile novas
|-
|Essence of Insulation || Periodically creates several slow moving Burning Orbs that explode after a duration
|-
|Essence of Opulence || 
|-
|Essence of Ruin || 
|-
|Essence of Seeking || Periodically creates yellows daggers on the ground which fly upward.
|-
|Essence of Sorcery || Periodically summons Risen Rattlers that fire an elemental projectile
|-
|Essence of Thawing || Periodically creates two icy orbs that explode into projectile novas
|-
|Essence of the Body || Periodically fires vertical beams of red energy from the sky (similar to Count Geonor) that deal physical damage.
|-
|Essence of the Infinite || Periodically creates yellows daggers on the ground which fly upward.
|-
|Essence of the Mind || Creates sigils on the ground that deals lightning damage and inflicts Shock
|-
|Essence of Delirium || 
|-
|Essence of Horror || 
|-
|Essence of Hysteria || 
|-
|Essence of Insanity || 
|-
|Essence of the Abyss || Adds a random Abyssal monster modifier. Does not provide any other additional effects.
|}

## Related atlas passive skills
The following atlas passive skills are related to essences:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.stat_text_raw LIKE "%Essence%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Added 7 new types of Essences.
* Essences now upgrade to better tier instead of random. {{undocumented}}
}}
{{Version history table row|0.2.0h|
* Added quick-use Currency buttons to Strongboxes and monsters imprisoned in Essences. These buttons will only be visible if you have the currency items in your inventory.
}}
{{Version history table row|0.2.0d|
* Flesh Larva monsters can no longer be imprisoned in Essences.
}}
{{Version history table row|0.2.0|
* Essences can now have Vaal Orbs applied to them to corrupt the Essences with a range of unpredictable outcomes. Greater Essences are possible to be upgraded to four new Corrupted Essences.
}}
{{Version history table row|0.1.1|
* A number of Maps now have 50% more chance to contain Essences.
* Maps that are only exclusively found in Biomes containing Citadels now have 50% more chance to contain Essences, Strongboxes and Shrines.
* Monsters now have increased Toughness per Essence modifier affecting them.
* Added a small delay before monsters released from Essence Monoliths can use their skills.
* Improved the telegraphing of the anchor drop from monsters affected by Essence of Torment.
* Improved the visuals of the area of effect from monsters affected by Essence of Electricity. The time before the area of effect explodes has also been increased.
* Patrolling monsters can no longer be imprisoned in Essences.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
{{sister|poewiki=Essence}}
