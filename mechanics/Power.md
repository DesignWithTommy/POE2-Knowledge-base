# Power
source: https://www.poe2wiki.net/wiki/Power
last_edit: 2026-12-15T02:29:31Z
categories: Game mechanics

{{Keyword infobox|Power}}
{{about|monster power|the Charge|Power charge}}
Power is a value assigned to each enemy based on their strength and rarity, which is used to indicate some monsters being more challenging than others. Power is used to calculate mechanics such as the amount of flask and charm charges gained on kill, scaling effect from Warcries, and Energy gained for Trigger gems.

## Mechanics
Monster power is determined based on their base power value multiplied by their rarity coefficient. The base power of a monster is directly correlated to their internal monster life multiplier; for example, a Skeletal Reaver has a 70% multiplier, indicating they have 70% of the maximum life of an average monster and base 0.7 Power. The rarity coefficient multiplies the base power by 1, 2, or 5, depending on whether the monster is normal, magic, or rare. A rare Skeletal Reaver would have 3.5 Power. If the monster is unique, the monster's power is 20, regardless of the base power value.

Player entities have a Power of 1. Player-created objects do not have Power.

In practice, this means the total Monster Power of an encounter is often in a similar range regardless of whether you are fighting a boss, a magic pack, or a large group of weak monsters:

* 15 × 1 = 15 - normal pack
* 20 × 0.5 + 2 × 3 = 16 - mixed normal pack (with small and big ones)
* 5 × 3 = 15 - magic pack
* 1 × 5 + 10 × 1 = 15 - rare pack
* 1 × 20 = 20 - boss

Total Monster Power is therefore often around 15–20.

There are multiple unique items that allow players to directly increase monster power, either by doubling the monster's base power or by adding a flat amount of additional power.
* Grip of Kulemak: Targets affected by Abyssal Wasting in your Presence have double Power
* Redblade Banner: Enemies in your Presence count as having double Power
* Eyes of the Runefather or Legacy of Eyes of the Runefather: Off-hand Hits inflict Runefather's Challenge (+5 power)
* Sadist's Mercy: Enemies in your Presence have additional Power equal to their Gruelling Madness (up to +10 power)
The modifiers that double an enemy's power (Redblade Banner and Grip of Kulemak) do not stack with each other. The modifiers that add flat amount of power (Eyes of the Runefather and Sadist's Mercy) can stack with each other. This added power is not scaled by the enemy's rarity multiplier, nor is it doubled by Redblade Banner or Grip of Kulemak.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%power%"
  AND items.stat_text NOT LIKE "%power charge%"
  AND items.stat_text NOT LIKE "%empower%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%power%"
  AND items.stat_text NOT LIKE "%power charge%"
  AND items.stat_text NOT LIKE "%empower%"
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%power%"
  AND items.stat_text NOT LIKE "%power charge%"
  AND items.stat_text NOT LIKE "%empower%"
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Power%" 
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
{{Query base passive skills
|where=passive_skills.stat_text LIKE "%power%"
  AND passive_skills.id NOT LIKE "%Atlas%"
  AND passive_skills.stat_text NOT LIKE "%empower%"
  AND passive_skills.stat_text NOT LIKE "%power charge%"
  AND passive_skills.stat_text NOT LIKE "%volatile power%"
}}

### Keystones
{{Query keystone passive skills
|where= passive_skills.stat_text LIKE "%power%"
  AND passive_skills.id NOT LIKE "%Atlas%"
  AND passive_skills.stat_text NOT LIKE "%power charge%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* In the rare cases where a player's Power is relevant, they now have 1 Power (previously 5).
}}
{{Version history table row|0.2.0|
* Player-created objects, such as Ice Crystals, no longer have a Monster Power value.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
