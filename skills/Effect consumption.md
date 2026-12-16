# Effect consumption
source: https://www.poe2wiki.net/wiki/Effect_consumption
last_edit: 2026-12-09T22:36:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Pages with broken skill links

{{Keyword infobox|Consume}}
Effect consumption is a property of certain skills and support gems that involve removing a debuff on the targeted enemy to improve or add a skill effect. Skills which consume debuffs have the Payoff tag.

## Mechanics
Only a single consumption effect can occur for each debuff at a time (e.g. two Shock consumption effects cannot occur simultaneously), and effects from skills take priority over support gem effects (e.g. Blood Hunt consumes Bleeding, therefore Haemocrystals cannot also consume Bleeding). 

Skills which consume a charge or a status effect cannot also generate the same charge or re-apply the same status effect.

Freeze and Pin can be consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Freeze or Pin consumed a single time, Rare enemies can have their Freeze or Pin consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been consumed enough times to fully remove it.

## Skill gems
Skill Gems that are related to effect consumption:

### Consuming charges
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (skill_gems.gem_description LIKE "%consum%frenzy%charge%"
    OR skill_gems.gem_description LIKE "%consum%power%charge%"
    OR skill_gems.gem_description LIKE "%consum%endurance%charge%"
    OR items.stat_text LIKE "%consum%endurance%charge%"
)
AND items.name != "Sniper's Mark"
AND items.name != "Profane Ritual"
AND items.name != "Disengage"
}}

### Consuming ailments/debuffs
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (skill_gems.gem_description LIKE "%consum%ignite%"
    OR skill_gems.gem_description LIKE "%consum%freeze%"
    OR skill_gems.gem_description LIKE "%freeze%consum%"
    OR skill_gems.gem_description LIKE "%consum%shock%"
    OR skill_gems.gem_description LIKE "%consum%bleed%"
    OR skill_gems.gem_description LIKE "%consum%poison%"
    OR skill_gems.gem_description LIKE "%consum%fully%broken%armour%"
    OR skill_gems.gem_description LIKE "%mark%consum%"
    OR items.stat_text LIKE "%consum%fully%broken%armour%"
    OR skill_gems.gem_description LIKE "%consum%debuff%"
)
AND (skill_gems.gem_description NOT LIKE "%consum%corpse%" AND skill_gems.gem_description NOT LIKE "%corpse%consum%")
AND (items.stat_text NOT LIKE "%consum%from%flask%")
AND items.name != "Charged Staff"
AND items.name != "Wind Serpent's Fury"
OR items.name = "Acidic Concoction"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
   AND (skill_gems.gem_description LIKE "%consum%frenzy%charge%"
    OR skill_gems.gem_description LIKE "%consum%power%charge%"
    OR skill_gems.gem_description LIKE "%consum%endurance%charge%"
    OR items.stat_text LIKE "%consum%endurance%charge%"
    OR items.stat_text LIKE "%one%of%each%charge%"
    OR skill_gems.gem_description LIKE "%consum%ignite%"
    OR skill_gems.gem_description LIKE "%consum%freeze%"
    OR skill_gems.gem_description LIKE "%freeze%consum%"
    OR skill_gems.gem_description LIKE "%consum%shock%"
    OR skill_gems.gem_description LIKE "%consum%bleed%"
    OR skill_gems.gem_description LIKE "%consum%poison%"
    OR skill_gems.gem_description LIKE "%consum%fully%broken%armour%"
    OR skill_gems.gem_description LIKE "%mark%consum%"
    OR items.stat_text LIKE "%consum%fully%broken%armour%"
    OR skill_gems.gem_description LIKE "%consum%debuff%"
)
AND skill_gems.gem_description NOT LIKE "%consum%energy%"
AND (skill_gems.gem_description NOT LIKE "%consum%corpse%" AND skill_gems.gem_description NOT LIKE "%corpse%consum%")
}}

## Support gems
Support Gems that are related to effect consumption:

{{Skill table
|where=items.class_id IN ("Support Skill Gem")
   AND items.stat_text LIKE "%consum%"
   AND items.stat_text NOT LIKE "%consume%corpse%"
   AND items.stat_text NOT LIKE "%corpse%consum%"
   AND items.stat_text NOT LIKE "%consume%rage%"
   AND items.stat_text NOT LIKE "%consume%flask%charge%"
   AND items.stat_text NOT LIKE "%consume%bolt%"
   AND items.stat_text NOT LIKE "%consume%volt%"
   AND items.stat_text NOT LIKE "%seal%consum%"
   AND items.stat_text NOT LIKE "%incision%consum%"
|orderBy=skill_gems.gem_tier, skill_gems.primary_attribute
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%consum%"
AND items.stat_text NOT LIKE "%consum%corpse%"
AND items.stat_text NOT LIKE "%consum%flask%charge%"
AND items.stat_text NOT LIKE "%consum%bolt%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to consumption:
{{Query base passive skills
|where=passive_skills.stat_text LIKE "%consume%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to consumption:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%consume%"
}}

### Keystones
The following Keystones are related to consumption:
{{Query keystone passive skills
|where=passive_skills.stat_text LIKE "%consume%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Freeze and Pin can now be Consumed on enemies multiple times before the immobilisation is removed. By default, Normal and Magic Enemies can have their Freeze or Pin Consumed a single time, Rare enemies can have their Freeze or Pin Consumed twice, and Unique monsters three times. Enemies with a Debuff consumed this way will not become immune until the effect has been Consumed enough times to fully remove it. There are also methods available for increasing the number of times you can consume these effects.
}}
{{Version history table row|0.3.0|
* Fixed a bug where some skills were still granting debuff immunities to enemies after failing to consume those debuffs from them. Immunity is now only granted on successful consumption.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
