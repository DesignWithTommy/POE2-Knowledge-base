# Curse
source: https://www.poe2wiki.net/wiki/Curse
last_edit: 2026-06-05T15:48:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Debuffs, Gem tags, Pages with broken skill links

{{Keyword infobox|Curse}}
Curses are Debuffs that apply a certain downside on the recipient, weakening them. By default, the player can apply a maximum of one Curse on an enemy, which can be increased. Curse skills can only apply the curse on enemies within a certain monster level, which increases with gem level.

## Special Interactions
*All curses create Runic Inscriptions.
*Decaying Hex: If a curse is supported by Decaying Hex, it can be spread via the use of Contagion, as its Chaos Damage qualifies it as a non-ailment chaos debuff.

## Related skills
The following skills have the Curse gem tag or are related to curses:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Curse" OR items.stat_text LIKE "%curse%" OR skill_gems.gem_description LIKE "%curse%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Curse" OR items.stat_text LIKE "%curse%" OR skill_gems.gem_description LIKE "%curse%")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Curse" OR items.stat_text LIKE "%curse%" OR skill_gems.gem_description LIKE "%curse%")
}}

## Related unique items
The table below lists unique items that are related to curses:

{{Drop enabled unique item table
|tables=item_stats
|join=items._pageID=item_stats._pageID
|where=items.stat_text LIKE "%curse%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to curses:

{{Query base passive skills
|where=passive_skill_stats.id LIKE "%curse%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to curse:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%curse%"
  OR passive_skills.name = "Inevitability"
}}

### Keystones
The following Keystones are related to curse:
{{Query keystone passive skills
|where=
   passive_skills.stat_text LIKE "%curse%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Curse Area passive skills on the Passive Tree have been halved, now granting 10% Curse Area of Effect (previously 20%). The Zone of Control Notable skill now grants 20% increased Curse Area of Effect (previously 40%) but also grants 10% increased Curse Magnitudes (previously 8%). The Curse Area small passives on the Lich and Abyssal Lich now grant 15% increased Curse Area (previously 25%).
* Curse Area of Effect Mods on Jewels have been reduced. Regular Jewels now grant 8-12% Curse Area of Effect (previously 15-25%) and Timeless Jewels now grant 3-6% (previously 6-12%).
}}
{{Version history table row|0.3.0|
* Curse skills and skills that apply Elemental Exposure now can't apply those debuffs to enemies that are significantly higher level than the skill's own level requirement. This requirement is fairly lenient and disappears completely by high gem levels.
* Higher Rarity enemies are now less affected by Curses. Curses have 15% less effect on Magic monsters, 30% less effect on Rare monsters, and 50% less effect on Unique monsters.
}}
{{Version history table row|0.2.0b|
* All Curse Skill Gems now have a higher growth of radius per Level. Starting at 1.5 metres at Level 1, Growing to 3.1 metres (from 2.1 metres) at Level 20.
}}
{{Version history table row|0.2.0|
* Modifiers to curse effect have been changed to instead apply to curse magnitude. This means that they are additive with any other modifiers to the effect of the debuff on the target. For example, curse magnitude and slow magnitude are now additive with each other for Temporal Chains.
* Curse Skills now apply their Curse after a 1.5 second delay (previously 1 second).
}}
{{Version history table row|0.1.0d|
* Auras and Curses that affect ally or enemy resistances now display values in the Skill popout panel.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
