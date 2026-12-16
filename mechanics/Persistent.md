# Persistent
source: https://www.poe2wiki.net/wiki/Persistent
last_edit: 2025-12-24T15:42:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Gem tags

{{Keyword infobox|Persistent}}
Persistent is used to describe buffs or effects that remain active indefinitely until they are manually deactivated or the required resource is depleted. These often take the form of auras or sustained buffs, which continuously consume a portion of Spirit to remain active. Unlike temporary buffs (which may have a duration and cooldown), persistent buffs are ongoing and do not expire as long as their conditions are maintained.

For instance, skills like Arctic Armour create effects that continuously grant defensive benefits. Persistent Minions, such as Skeletal Warrior, also use Spirit to stay active, respawning automatically after death.

## Activating Persistent Skills
Persistent skills need to be activated in the Skills Panel:
# Learn the desired persistent skill by cutting an appropriate level Uncut Spirit Gem
# Add the learned skill to a slot within the skills panel
# Still within the skills panel, right-click the desired persistent skill icon (in the row next to the skill name) to activate or de-activate the skill

Most persistent skills operation continuously or automatically and thus cannot be added to the skill bar. Some persistent skills, such as Invocation or Banner skills, have an active component. They still need to be toggled on as above in the Skills Panel, but this will only cause them to start building up a resource (Energy for invocations, Valour for banners). They still need to be added to the skill bar and activated like normal skills, spending their collected resource.

## Spirit Requirements
* You must have enough free Spirit to activate the persistent skill. Hovering over the persistent skill gem will indicate how much spirit is required.
* Some support gems for persistent skills have an additional Spirit cost. You must have the full amount of spirit available, or the persistent skill cannot be activated. If you have only enough spirit to cover the requirement for the persistent skill but not the support gem, then you must remove the support gem to allow the persistent skill to be activated.

## Related skills
The following skills have the Persistent gem tag:

### Minion skill
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND NOT (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Persistent" AND skill_gems.gem_tags HOLDS "Minion")
}}

### Buff skills
{{Skill table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem") AND (skill_gems.gem_tags HOLDS "Buff" AND skill_gems.gem_tags HOLDS "Persistent")
  AND (skill_gems.gem_tags HOLDS "Persistent" AND skill_gems.gem_tags HOLDS "Buff")
}}

## Support gems
{{Skill table
|where = items.class_id IN ("Support Skill Gem")
  AND (skill_gems.gem_tags HOLDS "Persistent")
}}

## Related passive skills
The following passive skills are related to persistent skills:

### Ascendancy passive skills
The following Ascendancy passive skills are related to persistent:
{{Query ascendancy passive skills
|where=passive_skills.stat_text LIKE "%persistent%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Support Gems which support skills "you use yourself" can no longer support Persistent Skills. They can still support gems that have both a persistent component and a manually activated component, such as Plague Bearer.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
