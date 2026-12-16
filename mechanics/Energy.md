# Energy
source: https://www.poe2wiki.net/wiki/Energy
last_edit: 2026-12-09T15:57:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Resources

{{Keyword infobox|Energy}}
Energy is a mechanic on Meta gems which determines how often when they will trigger.

## Mechanics
Each meta gem builds up and uses energy independently, even if multiple copies of the same meta gem are used. If multiple skills are socketed in a meta gem, their energy values are combined, and all socketed skills are triggered simultaneously when energy reaches maximum. Multiple copies of the same skills can be used. Energy gained exceeding the maximum is discarded upon resetting the counter.

Energy rounds down to 0.01 precision.

### Invocation skills
Invocation skills work differently from other trigger meta skills. Instead of triggering the socketed skills whenever it reaches full energy, it is stored until the Invocation skill is used, triggering the socketed spells a number of times based on the total amount of energy stored.

Ritual Cadence causes Invocations to trigger a skill once every 2 seconds instead.

## Related skills
{{Skill table
|where=items.class_id="Meta Skill Gem" AND items.stat_text LIKE "%Energy%"
}}

## Related passive skills
The following passive skills are related to energy:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%energy%" AND passive_skill_stats.id NOT LIKE "%energy_shield%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%energy%" AND passive_skill_stats.id NOT LIKE "%energy_shield%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to energy:
{{Query ascendancy passive skills
|where= passive_skills.stat_text LIKE "%energy%" AND passive_skills.stat_text NOT LIKE "%energy shield%"
}}

### Keystones
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%energy%" AND passive_skills.stat_text NOT LIKE "%energy shield%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Generating Energy with Skills modified by the percentage of the enemy's Ailment Threshold is now accurate to it's description, and the percentage is capped at 100%, resulting in the maximum base Energy generated per instance of Energy generation being equal to Monster Power of the target. Previously, scaling damage beyond a certain point relative to enemy Ailment Threshold resulted in generating more Energy.
}}
{{Version history table row|0.2.0|
* Fixed a bug where the "chance for Trigger Skills to refund half of Energy spent" description could disappear if the chance was over 100%. This was just a display issue with the description.
}}
{{Version history table row|0.1.1c|
* Hitting inanimate objects, such as Ice Crystals, Tempest Bell or Vine Arrow plants, can no longer cause your trigger skills to generate energy.
}}
{{Version history table row|0.1.1|
* Skills socketed in a Meta Gem's sockets can no longer gain energy.
}}
{{Version history table row|0.1.0d|
* Trigger gem energy gain was not in the right place and it was far too easy to use ailments to trigger spells. One problem with the previous system is that if we balanced it to make triggering happen in boss fights then the triggering would happen far too often during clearing. 
** In order to address this we are now making "Monster Power" part of the calculation for energy gain. This means that it's far easier to trigger skills from Unique Monsters than it is from normal monsters, but you also hit many more normal monsters when fighting. 
** Another issue was using low level skills with unconditional ailment applications such as Flame Wall to ignite enemies for triggering. In order to make the source of the ignite matter we are making the energy gain be dependent on the strength of the ignite. 
** We have also rebalanced all energy gain across the board.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}
