# Bleeding
source: https://www.poe2wiki.net/wiki/Bleeding
last_edit: 2026-12-11T13:27:49Z
categories: Ailments, Articles with missing files, Pages with broken skill links

{{Keyword infobox|Bleeding}}
Bleeding or bleed is a damaging ailment that deals physical damage over time. 

__TOC__

## Mechanics
Bleeding deals 30% of a hit's physical damage dealt (before mitigation and damage taken modifiers) as physical damage over time per second. Bleeding lasts 8 seconds on monsters and 5 seconds on players. Bleeding on monsters (not players) deal an extra 100% damage while the target is moving, or if the bleeding is Aggravated. This percentage is affected multiplicatively by ailment magnitude. Ailment damage cannot be scaled directly; however, it can be indirectly scaled by modifying the hit damage.

Bleeding does not stack; each instance of bleeding has an independent duration and only the highest damage instance of bleeding will deal damage.

Bleeding chance depends on an explicit chance to inflict Bleeding.

The damage over time from bleeding bypasses energy shield and damages life directly. It also cannot be redirected to another resource, such as to Mana with Mind Over Matter.

Note that bleeding can be applied by any skill that can hit, not exclusively attacks.

### Aggravate
{{Keyword infobox|Aggravate}}
Aggravate is a mechanic primarily related to bleeding. When a bleeding debuff is aggravated, it causes that bleeding debuff to permanently deal extra base damage over time, equivalent to if the target was moving. This multiplier does not stack even if the target is actually moving.

Each instance of aggravated bleeding is independent from all other instances of bleeding. A bleeding debuff that is aggravated will remain aggravated until its duration expires.

### Rupture
Rupture is a mechanic primarily related to bleeding. When a bleeding debuff is ruptured, it causes that bleeding debuff to deal damage more quickly.

### Blood Loss
{{Main|Blood Loss}}

Blood Loss refers to the total amount of damage a target has taken from physical damage over time, which includes Bleeding. Blood Loss amount is shown as a darker red bar on the target's life bar and is used for certain skills.

## Related mechanics
### Incision
{{main|Incision}}
Incision is a stacking debuff that applies +10% chance to apply Bleeding per stack. When a target becomes inflicted with Bleeding, all stacks of Incision are removed from them.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%bleed%" OR items.stat_text LIKE "%aggravate%" OR skill_gems.gem_description LIKE "%bleed%")
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (items.stat_text LIKE "%bleed%" OR items.stat_text LIKE "%aggravate%" OR skill_gems.gem_description LIKE "%bleed%")
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (items.stat_text LIKE "%bleed%" OR items.stat_text LIKE "%aggravate%" OR skill_gems.gem_description LIKE "%bleed%")
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%bleed%" OR items.stat_text LIKE "%aggravate%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to bleeding:
### Chance to inflict bleeding
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_chance_to_inflict_bleeding_%" OR passive_skill_stats.id LIKE "bleed_on_crit%"
}}

### Bleeding magnitude
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%bleeding_effect%" OR passive_skill_stats.id LIKE "%bleeding_magnitude%"
}}

### Bleeding duration
{{Query base passive skills
|where=
  passive_skill_stats.id = "base_bleed_duration_+%"
}}

### Aggravate bleeding
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%bleed%" AND passive_skill_stats.id LIKE "%aggravate%"
}}

### Miscellany
{{Query base passive skills
|where= passive_skill_stats.id LIKE "%bleeding%"
  AND passive_skill_stats.id NOT IN ("base_chance_to_inflict_bleeding_%", "base_bleed_duration_+%")
  AND passive_skill_stats.id NOT LIKE "bleed_on_crit%"
  AND passive_skill_stats.id NOT LIKE "%bleeding_effect%"
  AND passive_skill_stats.id NOT LIKE "%bleeding_magnitude%"
  AND passive_skill_stats.id NOT LIKE "%aggravate%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skills.id LIKE "%bleed%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to bleeding:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%bleed%"
}}

### Keystones
The following keystones are related to bleeding:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%bleed%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The base Magnitude of Bleeding is now Physical damage per second equal to 30% of the Pre-mitigation Physical damage of the Hit that inflicted it (previously 15%).
* Bleeding now has a base duration of 8 seconds on Monsters (previously 5 seconds). Players and Minions are not affected by this change.
* Removed sources of Bleeding and Poison from the Passive Skill Tree, to support the goal of these ailments being harder to inflict but more powerful. This includes sources of Incision.
}}
{{Version history table row|0.5.0|
* Bleed damage on players is no longer increased while the player is moving. This change does not affect bleeds players apply to monsters.
* Fixed a bug where many bleed chance modifiers did not apply to Thorns damage.
* Fixed various bugs with bleed modifiers not working on bleeds inflicted by Spell Hits.
}}
{{Version history table row|0.2.0e|
* Bleeding no longer only considers damage dealt to the target's life. Damage dealt to energy shield (or mana) can now cause bleeding.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
