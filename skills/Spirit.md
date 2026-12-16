# Spirit
source: https://www.poe2wiki.net/wiki/Spirit
last_edit: 2026-12-15T18:04:12Z
categories: Pages with broken skill links, Resources

{{Keyword infobox|Spirit}}
Spirit is a resource that can be reserved to activate persistent buffs, summon permanent minions, and enable trigger meta gems. Characters have no spirit by default, though they can gain up to 100 permanent Spirit through quest rewards during the campaign. Otherwise, spirit is primarily granted by equipment and ascendancy passives.

__TOC__

## Mechanics
Persistent buffs and permanent minions that are granted by items such as sceptres or from ascendancy passive skills do not reserve spirit.

## Non-item sources
### Quest rewards
These quest items grant permanent maximum Spirit:

* Gembloom Skull: +30 Spirit. Dropped by The King in the Mists in Freythorn (Act 1)
* Gemrot Skull: +30 Spirit. Dropped by Ignagduk, the Bog Witch in The Azak Bog (Act 3)
* Gemcrust Skull: +40 Spirit. Dropped by Heart of the Blight in Blighted Crypt (Act 5)

## Item sources
### Implicit modifiers
The following items grant spirit through implicit modifiers:
{{Item table
|where = items.class_id NOT IN ("MiscMapItem", "Map", "DivinationCard", "Microtransaction", "HideoutDoodad", "Active Skill Gem", "Support Skill Gem", "Meta Skill Gem", "UniqueFragment", "QuestItem", "StackableCurrency", "SoulCore", "Omen", "MapFragment", "PinnacleKey", "Idol")
  AND items.rarity_id = "normal" AND items.stat_text LIKE "%Spirit%"
|orderBy = items.class_id, items.required_level, items.name
|stat=1
|level=1
}}

### Explicit modifiers
The following is a list of explicit modifiers affecting spirit on regular equipment:
{{Query spawnable modifiers
|where=
  mods.stat_text LIKE "%spirit%"
  AND mods.domain = 1
  AND mod_spawn_weights.value > 0
|spawn_weights=1
|generation_type=1
|q_orderBy=mods.domain ASC, mods.generation_type ASC, mods.id ASC, mods.required_level ASC
}}

Additionally, exclusive desecrated modifiers affecting spirit can be crafted through the use of preserved bone currency obtained through Abyss content:
{| class="wikitable"
! Name !! Level !! Generation Type !! Stats !! Item Type
|-
| Amanamu's || style="text-align:center;" | 65 || style="text-align:center;" | Prefix || +(35—50) to Spirit || 
Staff
|-
| of Amanamu || style="text-align:center;" | 65 || style="text-align:center;" | Suffix || (4—8)% increased Spirit Reservation Efficiency of Skills || 
Helmet
|-
| of Amanamu || style="text-align:center;" | 65 || style="text-align:center;" | Suffix || (6—12)% increased Spirit Reservation Efficiency of Skills || 
Body Armour
|-
| of Amanamu || style="text-align:center;" | 65 || style="text-align:center;" | Suffix || (5—10)% increased Spirit Reservation Efficiency of Skills || 
Weapon
|}

### Unique modifiers
The following unique items grant spirit through special modifiers:
{{Drop enabled unique item table
|where= items.stat_text LIKE "%Spirit%" AND items.stat_text NOT LIKE "%Azmeri%Spirit%"
|large=1
|level=1
|stat=1
}}

## Passive skills
The following passive skills are related to spirit:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%spirit%"
  AND passive_skills.id NOT LIKE "%Atlas%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND passive_skill_stats.id LIKE "%spirit%"
|large=1
|stat_text=1
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to spirit:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%spirit%"
  AND passive_skills.name != "Sacred Unity"
}}

### Keystones
The following Keystones are related to spirit:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%spirit%"
  AND passive_skills.id NOT LIKE "%atlas%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0d|
* Skills which reserve spirit now display their final, modified spirit reservation on the skill information popout.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{Reflist|refs=
}}
