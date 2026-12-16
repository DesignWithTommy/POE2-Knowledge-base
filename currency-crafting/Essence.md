# Essence
source: https://www.poe2wiki.net/wiki/Essence
last_edit: 2026-09-05T21:51:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Essences

{{about|the currency|the encounter type|Essence (encounter)}}
Essences are a type of currency item. They are dropped by essence encounters. Essences will add a guaranteed modifier to an item.

Essences can appear starting from Act 2.

## Mechanics
Lesser, normal and greater tier essences will upgrade {{c|magic|magic}} items to {{c|rare|rare}} items, while perfect and corrupted essences will remove a random modifier and augments a {{c|rare|rare}} item with new one. 

The modifier added by an essence is fixed. Like other modifiers, each essence modifier also has its own level requirement; it will overwrite the item's default required level if it is higher.

Using a Vaal Orb on an imprisoned monster will corrupt it and modify the essences it's holding in unpredictable ways. Outcomes include:

* No change, besides adding the "Corrupted" tag.
* Essence monsters are freed immediately
* Add an additional random essence
* Reroll all essences, transforming them into the same tier of essences
* Upgrade an essences to their next tier, or upgrade perfect essences into a random Corrupted Essence.

Once Inexplicable Alchemy is allocated, an Exalted Orb can be used on an imprisoned monster once to add a random essence to it.

## List of essences
{| class="wikitable" style="text-align:center;"
! colspan="14" | Essence Stash Tab
|-
| Body
| Lesser Essence of the Body
| Essence of the Body
| Greater Essence of the Body
| Perfect Essence of the Body
| 
| 
| 
| 
| Lesser Essence of Command
| Essence of Command
| Greater Essence of Command
| Perfect Essence of Command
| Command
|-
| Mind
| Lesser Essence of the Mind
| Essence of the Mind
| Greater Essence of the Mind
| Perfect Essence of the Mind
| 
| 
| 
| 
| Lesser Essence of Abrasion
| Essence of Abrasion
| Greater Essence of Abrasion
| Perfect Essence of Abrasion
| Abrasion
|-
| Enhancement
| Lesser Essence of Enhancement
| Essence of Enhancement
| Greater Essence of Enhancement
| Perfect Essence of Enhancement
| 
| 
| 
| 
| Lesser Essence of Sorcery
| Essence of Sorcery
| Greater Essence of Sorcery
| Perfect Essence of Sorcery
| Sorcery
|-
| Flames
| Lesser Essence of Flames
| Essence of Flames
| Greater Essence of Flames
| Perfect Essence of Flames
| 
| 
| 
| 
| Lesser Essence of Haste
| Essence of Haste
| Greater Essence of Haste
| Perfect Essence of Haste
| Haste
|-
| Insulation
| Lesser Essence of Insulation
| Essence of Insulation
| Greater Essence of Insulation
| Perfect Essence of Insulation
| 
| 
| 
| 
| Lesser Essence of Alacrity
| Essence of Alacrity
| Greater Essence of Alacrity
| Perfect Essence of Alacrity
| Alacrity
|-
| Ice
| Lesser Essence of Ice
| Essence of Ice
| Greater Essence of Ice
| Perfect Essence of Ice
| 
| colspan="2" | Corrupted
| 
| Lesser Essence of Seeking
| Essence of Seeking
| Greater Essence of Seeking
| Perfect Essence of Seeking
| Seeking
|-
| Thawing
| Lesser Essence of Thawing
| Essence of Thawing
| Greater Essence of Thawing
| Perfect Essence of Thawing
| 
| Essence of Hysteria
| Essence of Horror
| 
| Lesser Essence of Battle
| Essence of Battle
| Greater Essence of Battle
| Perfect Essence of Battle
| Battle
|-
| Electricity
| Lesser Essence of Electricity
| Essence of Electricity
| Greater Essence of Electricity
| Perfect Essence of Electricity
| 
| Essence of Delirium
| Essence of Insanity
| 
| Lesser Essence of the Infinite
| Essence of the Infinite
| Greater Essence of the Infinite
| Perfect Essence of the Infinite
| Infinite
|-
| Grounding
| Lesser Essence of Grounding
| Essence of Grounding
| Greater Essence of Grounding
| Perfect Essence of Grounding
| 
| colspan="2" | Misc.
| 
| Lesser Essence of Opulence
| Essence of Opulence
| Greater Essence of Opulence
| Perfect Essence of Opulence
| Opulence
|-
| Ruin
| Lesser Essence of Ruin
| Essence of Ruin
| Greater Essence of Ruin
| Perfect Essence of Ruin
| 
| Essence of the Abyss
| Essence of the Breach
|
|
|
|
|
| 
|}

### List of lesser essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Lesser Essence%" AND items.drop_text NOT LIKE "%Corrupt%"
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

### List of regular essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Essence%" AND items.drop_text NOT LIKE "%Corrupt%"  AND items.name NOT LIKE "%Essence of the Abyss%"
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

### List of greater essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Greater Essence%"
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

### List of perfect essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Perfect Essence%"
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

### List of corrupted essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND
(items.name LIKE "Essence of Delirium%"
OR items.name LIKE "Essence of Horror%"
OR items.name LIKE "Essence of Hysteria%"
OR items.name LIKE "Essence of Insanity%")
|large=1
|drop_level=1
|stack_size=1
|description=1
|drop_text=1
}}

### List of miscellaneous essences
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "Essence%" AND items.drop_text NOT LIKE "%Corrupt%"  AND items.drop_text NOT LIKE "Drop from monsters frozen in essences."
|large=1
|drop_level=1
|stack_size=1
|description=1
|drop_text=1
}}

## Related atlas passive skills
The following atlas passive skills are related to essences:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skill_stats.id LIKE "%essence%"
  AND passive_skills.id NOT LIKE "%AtlasGeneric%"
  AND passive_skills.id NOT LIKE "%AtlasBoss%"
  OR passive_skills.id = "AtlasGenericNotable29"
}}

## Related omens
These omens can be used alongside an essence:
{{Drop enabled base item table
|where = items.class_id = "omen" AND items.description LIKE "%Essence%"
|large=1
|description=1
}}

## See also
* Alloy

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Essence Monster Packs are now affected by modifiers to Pack Size.
}}
{{Version history table row|0.3.0|
* Essences now have 4 tiers: Lesser, Normal, Greater, and Perfect.
* Instead of adding a modifier of a certain tag, Essences now add a specific modifier, depending on the Tier of Essence and type of item it is being applied to.
* Lesser, Normal, and Greater Essences can upgrade a Magic item to Rare, adding a guaranteed modifier.
* Perfect Essences and Essences obtained through Corruption remove a random modifier and augments a Rare item with a new guaranteed modifier.
* Added 7 new types of Essences.
* Essences of Torment have been renamed to Essences of Abrasion.
* Essence of Hysteria now augments different guaranteed modifiers based on the type of item it is applied to.
* Essences now upgrade to better tier instead of random. {{undocumented}}
}}
{{Version history table row|0.2.1|
* Massively increased the chance for Corrupting a monster trapped in essence to upgrade essences to greater, and greater to corrupted.
}}
{{Version history table row|0.2.0f|
* Reduced the damage of the Essence of the Infinite Monster modifier.
}}
{{Version history table row|0.1.1|
* Fixed a bug where Damage Gained as Fire, Cold and Lightning were missing tags, causing Essences to be unable to roll these modfiiers.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
