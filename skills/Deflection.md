# Deflection
source: https://www.poe2wiki.net/wiki/Deflection
last_edit: 2026-08-31T02:46:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Combat mechanics, Pages with broken skill links

{{keyword infobox|Deflect}}
Deflection is type of mitigation. It grants a chance to take less damage from a hit by a percentage. Like Evasion, chance to deflect is based on the defender's Deflection Rating against the attacker's Accuracy Rating. Most sources of Deflection Rating scale with the user's Evasion Rating, acting as a supplementary mitigation tool for evasion-based builds.

__TOC__

## Mechanics
The formula to calculate deflection chance is as follows: 

{{math|formula=
\text{Uncapped Chance to Deflect} = \left(1 - {\text{Attacker's Accuracy} \over (\text{Attacker's Accuracy} + \text{Defender's Deflection Rating }*0.12)}\right) * 150\%
}}

Deflection chance is capped at 95%.

Unlike Evasion, Deflection will work against boss attacks with a red flash.

## Related mechanics
### Tailwind
{{main|Tailwind}}
Tailwind grants 1% of Damage from Deflected Hits prevented per stack. At 10 stacks, it will cause Deflection to reduce incoming damage by 50%.

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%deflect%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to deflection:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%deflect%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to deflection:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%deflect%"
}}

### Keystones
The following Keystones are related to deflection:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%deflect%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* The formula for chance to Deflect has been adjusted to provide better scaling with investment into Deflection Rating, with a cap of 95% chance to Deflect (similar to chance to Evade being capped at 95%).
* The new chance to Deflect is = 150*(1 - A/(A + 0.12*D)), where A = attacker accuracy rating, and D = defender deflection rating. This makes for a linear path, that gets rewarded at higher investments.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}
