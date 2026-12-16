# Object
source: https://www.poe2wiki.net/wiki/Object
last_edit: 2025-12-11T19:08:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Game mechanics

An object is a non-hostile entity that is created through various skills. Many objects can be hit by or interact with your skills. Totems are considered objects.

## List of skills that create objects
### Ice Crystals
* Frost Wall
* Frozen Locus
* Glacial Bolt

### Offerings
{{Simple item list
|q_where = (items.class_id = "Active Skill Gem"
  OR items.class_id = "Meta Skill Gem")
  AND items.name LIKE "% Offering"
}}

### Orbs
{{Simple item list
|q_tables = skill_gems
|q_join = items._pageName=skill_gems._pageName
|q_where = (items.class_id = "Active Skill Gem"
  OR items.class_id = "Meta Skill Gem")
  AND skill_gems.gem_tags HOLDS "Orb"
}}

### Totems
{{Simple item list
|q_tables = skill_gems
|q_join = items._pageName=skill_gems._pageName
|q_where = (items.class_id = "Active Skill Gem"
  OR items.class_id = "Meta Skill Gem")
  AND skill_gems.gem_tags HOLDS "Totem"
}}

### Other
* Earthshatter spikes
* Shield Wall walls
* Tempest Bell bell
* Tornado Shot tornado
* Toxic Growth pustule
* Vine Arrow pods
* Whirling Slash whirlwinds
* Whirlwind Lance whirlwinds

## Version history
{{Version history table header}}
{{Version history table row|0.2.0|
* Player-created objects, such as Ice Crystals, no longer have a Monster Power value.
* Shield Wall segment Life past Gem level 20 now matches that of Ice Crystals (from Frost Wall for example), this is a reduction in total Life. Explosion radius is now 4 metres (previously 3).
* Ice crystals can no longer apply on kill effects such as Herald of Ash and Trampletoe's overkill.
}}
{{Version history table row|0.1.1c|
* Hitting inanimate objects, such as Ice Crystals, Tempest Bell or Vine Arrow plants, can no longer cause your trigger skills to generate energy.
}}
{{Version history table row|0.1.1|
* Fixed a bug where some objects, such as Vine Arrow plants, were incorrectly counted as targets when dealing splash damage through the implicit modifier on the Cultist Greathammer base type.
}}
{{Version history table row|0.1.0e|
* Objects can no longer be armour broken. {{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Hazard
* Ice fragments
