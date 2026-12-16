# Critical hit
source: https://www.poe2wiki.net/wiki/Critical_hit
last_edit: 2026-12-11T13:27:10Z
categories: Combat mechanics, Pages with broken skill links

{{Distinguish|Critical Strike}}

{{Keyword infobox|Critical}}

A critical hit, or simply crit, is a property of hits that gains a damage multiplier based on its critical damage bonus. Additionally, critical hits can often enable or trigger other effects from items or passive skills.

## Mechanics
{{Keyword infobox|RerollCrit}}
{{Keyword infobox|ForksCrit}}
{{Keyword infobox|InevitableCriticalHits}}
### Critical hit check
When a skill is used or triggered, it performs a critical hit check by rolling a number. This roll ranges from 0 to 99.99, determining a threshold the skill's critical hit chance must exceed to deal a critical hit successfully. 

:For example: A player casts a spell and rolls a 12. When enemies are hit, those hits require a critical strike chance of 12.01% or greater to deal a critical hit.
While hits from the same skill will usually have the same critical hit chance, resulting in all-or-nothing behaviour, conditional modifiers and buffs/debuffs can cause critical hit chance to differ between enemies. 

* Critical hits are rolled for all hits from that skill. If a critical hit chance roll succeeds, all hits from that skill will be a critical hit.
** This does not apply to Sustained and Channelling skills which hit continuously while channelling. Sustained skill will roll critical hit chance for each hit individually, and channelling skills will roll critical hit chance for each cast interval of the channelled skill.
* Multi-projectile skills from players and allies roll crit independently, but projectiles from a monster's skill will either all crit or not crit.
* If critical hit chance is lucky, skills perform two crit checks and keep the lower requirement. If it is unlucky, the higher requirement is kept.
* If the user has Inevitable Critical Hits, failed critical hit chance rolls will be rerolled until it succeeds. Each time crit chance is rerolled, 50% less critical damage bonus will be applied to the final hit. This less critical hit damage penalty is additive; after 2 failed crit rolls, the hit will automatically become a crit.
* If critical hit chance is bifurcated, skills perform two crit checks that apply independently. If both are successful, critical hit damage bonus is applied twice. Luck applies to each bifurcated critical hit independently.
* If a critical hit can be evaded, such as from an attacks or by a monster, but the evasion check fails and lands a hit, evasion is checked again; if the the evasion check succeeds, the hit is downgraded to a non-critical hit. This does not affect the evasion entropy value.

### Critical hit chance
* Martial weapons have a base critical hit chance which is used for almost all attack skills. Unarmed skills have a base critical hit chance of 5%.
** Skills that use two weapons simultaneously calculate each hand's crit chance and damage separately, which are later combined into a single instance of damage. If either hand crits, the combined hit is considered a single crit. This does not retroactively scale a hand that non-crits, however.
** Skills that use two weapons independently calculate crit chance independently for each hit.
* Spells instead specify a base critical hit chance on the skill itself which can then be further modified. 
* Other allies including minions have an independent critical hit chance separate from the player.
* Modifiers that grant additional base critical hit chance (e.g. Critical Weakness, Critical Strike) are applied before modifiers that grant increased/decreased/more/less critical hit chance.

Effects which prevent critical strikes (e.g. Resolute Technique) take priority over effects that causes you to always deal critical strikes.

### Critical damage bonus
{{Keyword infobox|CriticalDamageBonus}}
Critical hits deal extra damage compared to a non-critical hit, the magnitude of which is determined by a stat called critical damage bonus, equivalent to "critical strike multiplier" or "crit multi" from Path of Exile 1. Critical damage bonus is a unique multiplier independent of all other damage multipliers. The default critical damage bonus for players and minions is +100%, or 200% of base damage. Monsters have 40% less bonus critical damage.

Critical damage bonus is calculated by first adding any sources of +#% to Critical Damage Bonus (e.g. on weapons or from Sniper's Mark) to the base critical damage bonus of +100%, then applying any other modifiers such as increases or reductions or more/less multipliers. Note that the modifier found on weapons and from Soul Core of Ticaba are local modifiers and only apply to that hits with that weapon.

## Related skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%critical%" AND items.stat_text NOT LIKE "%critical%hit%chance:%"
}}

### Persistent skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND items.stat_text LIKE "%critical%" AND items.stat_text NOT LIKE "%critical%hit%chance:%"
}}

## Related support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND items.stat_text LIKE "%critical%" AND items.stat_text NOT LIKE "%critical%hit%chance:%"
}}

## Related unique items
### Local critical hit chance
Items that have increases to their local critical hit chance.

{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    item_stats.id = "local_critical_strike_chance"
|level=1
|class=1
|crit=1
}}

### Global critical hit chance
Items that have global critical hit chance or other interactions with global critical hit chance.

{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    item_stats.id LIKE "%critical_strike_chance_+%%"
    AND item_stats.id NOT LIKE "%local%"
|level=1
|stat_column1_header=Generic
Crit. Chance
|stat_column1_format=%s%%
|stat_column1_stat_format=add
|stat_column1_stat1_id=critical_strike_chance_+% 
|stat_column2_header=Attack
Crit. Chance
|stat_column2_format=%s%%
|stat_column2_stat_format=add
|stat_column2_stat1_id=attack_critical_strike_chance_+%
|stat_column3_header=Spell
Crit. Chance
|stat_column3_format=%s%%
|stat_column3_stat_format=add
|stat_column3_stat1_id=spell_critical_strike_chance_+%
}}

### Critical damage bonus
Items that have global critical hit damage bonus or other interactions with global critical damage.

{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    item_stats.id LIKE "%critical_strike_multiplier%"
    AND item_stats.id NOT LIKE "%self_critical_strike_multiplier%"
|level=1
|stat_column1_header=+ crit bonus
|stat_column1_format=+%s%%
|stat_column1_stat_format=add
|stat_column1_stat1_id=local_critical_strike_multiplier_+
|stat_column2_header=% crit bonus
|stat_column2_format=%s%%
|stat_column2_stat_format=add
|stat_column2_stat1_id=base_critical_strike_multiplier_+
|stat_column3_header=% spell
crit bonus
|stat_column3_format=%s%%
|stat_column3_stat_format=add
|stat_column3_stat1_id=base_spell_critical_strike_multiplier_+
}}

### Other
Items with miscellaneous interactions with critical hits.
{{Drop enabled unique item table
|tables = item_stats
|join = item_stats._pageID=items._pageID
|where = 
    (items.stat_text LIKE "%critical%hit%"
    AND items.stat_text NOT LIKE "%critical%hit%chance%"
    AND item_stats.id NOT LIKE "%critical_strike_chance%"
    AND item_stats.id NOT LIKE "%self_critical_strike_multiplier%" 
    AND item_stats.id NOT LIKE "%critical_strike_multiplier%"
    AND item_stats.id NOT LIKE "%base%critical_strike_multiplier%")
  OR items.name = "Cadiro's Gambit"
|level=1
|stat=1
|large=1
|no_html=1
|limit=5000
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Removed almost all sources of increased Critical Hit chance from the Passive Skill Tree, as part of the suite of changes intended to bring crit scaling into line with other damage scaling options and prevent 100% crit chance from being easily reachable. The existing passive nodes have generally been replaced with conditional damage from Critically Hitting or Critical Damage Bonus.
}}
{{Version history table row|0.1.0e|
* Critical Strikes from Monsters now deal 40% less bonus Damage.
* (Hotfix 1) Fixed unintentionally lowering the base minion critical damage bonus from +50% to +30% in patch 0.1.0e. We have buffed base minion critical damage bonus to be +100% (higher than pre 0.1.0e values) to match the base player critical damage bonus. This will display incorrectly in the character panel until a later patch.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Critical strike}}
