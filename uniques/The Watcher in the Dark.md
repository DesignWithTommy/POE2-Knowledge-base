# The Watcher in the Dark
source: https://www.poe2wiki.net/wiki/The_Watcher_in_the_Dark
last_edit: 2026-12-15T05:13:58Z
categories: Abyss, Derived items, Items with improper modifiers, Pages with broken skill links, Unique staves

{{Item
|rarity_id                               = unique
|name                                    = The Watcher in the Dark
|class_id                                = Staff
|base_item                               = Rotwood Oar
|required_level                          = 65
|required_intelligence                   = 114
|inherent_skill1_id                      = AbyssalPactPlayer
|inherent_skill1_min_level               = 18
|inherent_skill1_max_level               = 20
|inherent_skill2_id                      = LightlessStalkerPlayer
|inherent_skill2_min_level               = 18
|inherent_skill2_max_level               = 20
|explicit1_text                               = +(100-150) to Spirit
|explicit2_text                               = +1 to Level of all Minion Skills
|explicit3_text                               = (10-20)% reduced Cast Speed
|explicit4_text                               = Minions deal (80-120)% increased Damage
|explicit5_text                               = Minions explode on death, dealing (8-12)% of their maximum life as Physical Damage to enemies within 2 metres
|explicit6_text                               = 
|explicit6_random_list                   = {{Item random list mods|where=mods.domain=28 AND mods.id LIKE "%UniqueWatcherVeiled%"}}
|flavour_text                            = With Kulemak destroyed and the Abyssals defeated, the
Master Below All could do nothing but wait... and plan.
As the cold crept in, an age of gods and heroes began.
|drop_text                               = Drops from Vessel of Kulemak.
|is_drop_restricted                      = true
|release_version                         = 1.0.0
}}

The Watcher in the Dark is a unique Rotwood Oar. The required level and attributes depend on the level of granted skill.

## Mechanics
{{sl|Abyssal Pact}}: Sacrifice some of a damageable Minion's life to deal Physical damage in an area around it.

{{sl|Lightless Stalker}}: Summons an immortal Lightless Stalker Minion which puts enemies it Hits under the Watcher's Gaze. Killing those enemies, or Hitting them if Rare or Unique, causes this skill to summon temporary Foul Eye Minions.

### Desecrated modifiers
This item randomly rolls a Desecrated suffix.

* 1 custom Desecrated prefix, listed below
* 1 Lich's Descrated prefix (specifically "Amanamu's", "Ulaman's", or "Kurgal's" staf modifiers)
* 1 Lich's Descrated suffix (specifically "of Amanamu", "of Ulaman", or "of Kurgal" staff modifiers)
* 1 Lich's Descrated prefix or suffix (specifically "Amanamu's", "Ulaman's", or "Kurgal's", or "of Amanamu, "of Ulaman", or "of Kurgal" staff modifiers)

{{Item acquisition}}

## List of custom desecrated suffix modifiers
{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=28 AND mods.id LIKE "%UniqueWatcherVeiled%" 
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Gallery
## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Unique Items}}
