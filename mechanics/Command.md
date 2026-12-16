# Command
source: https://www.poe2wiki.net/wiki/Command
last_edit: 2026-06-29T00:07:46Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Allies, Articles with missing files, Combat mechanics, Gem tags

{{about|Minion skills|chat commands|Chat command}}
Command skills are skills or actions that some permanent minions will use on command. Command skills can be placed in the skill bar in place of the permanent minion itself which can't be used directly.

Support gems applied to a minion will affect both the minion and its command skill, if applicable. Cast speed modifiers will also apply to the animation for issuing the commands.

## Skills
The following minions have a Command skill:
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND (items.stat_text LIKE "%command%" OR skill_gems.gem_description LIKE "%command%")
  AND skill_gems.gem_description NOT LIKE "%ignor%command%"
}}

## Support gems
The following support gems have the Command gem tag:
{{Skill table
|where = items.class_id IN ("Support Skill Gem") AND
  skill_gems.gem_tags HOLDS "Command"
}}

## Related passive skills
The following passive skills are related to command skills:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%command%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* All Command Skills now have a 50% movement speed penalty during skill use (previously 70%).
}}
{{Version history table row|0.4.0b|
* Commanding minions to use a skill while you are shapeshifted no longer reverts you to human form, except for channelled command skills.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{navbox Skills}}
