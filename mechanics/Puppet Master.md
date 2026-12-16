# Puppet Master
source: https://www.poe2wiki.net/wiki/Puppet_Master
last_edit: 2026-06-07T21:25:20Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Buffs

{{Status
| name                   = Puppet Master
| type                   = Buff
| description            = You have increased skill speed and reduced Movement Speed penalty of Command Skills

Your Minions deal increased Damage with Command Skills, and have increased Movement and Skill Speed
}}
{{Keyword infobox|PuppetMaster}}

Puppet Master is a buff that grants increased skill speed and reduced movement speed penalty for Command skills. The buff also grants the target's minions increased movement speed, skill speed, and damage with Command skills.

## Mechanics
## Related augments
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND (augments.stat_text LIKE "%puppet%master%" OR augments.stat_text_bonded LIKE "%puppet%master%")
|large=1
|drop_level=1
|augment_stats=1
|augment_stats_bonded=1
|augment_limit=1
}}

## Related unique items
{{Drop enabled unique item table
|where = items.stat_text LIKE "%puppet%master%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to Puppet Master:
{{Query base passive skills
|where= passive_skills.stat_text LIKE "%puppet%master%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}
