# Shapeshift
source: https://www.poe2wiki.net/wiki/Shapeshift
last_edit: 2026-12-15T21:24:19Z
categories: Articles with missing files, Gem tags

{{keyword infobox|Shapeshift}}
Shapeshifting skills transforms your character into a different form.

## Mechanics
When using a shapeshift skill, the character will automatically transform into the corresponding form, and will transform out of it when using a skill incompatible with the form (e.g. a spell or another weapon skill). Triggered skills and persistent skills do not end a shapeshift. Command skills will not cancel your shapeshift, unless it requires channelling.

Most shapeshift skills require a talisman, but there are also certain unique shapeshift forms such as Demon Form which function differently from regular shapeshifting.

### Animal form
Talismans grant the user the ability to transform into one of three different animal forms. When equipped, players can select one of three forms: Bear, Werewolf, or Wyvern. Bear and Werewolf are available at any character level; Wyvern requires reaching character level 6 (skill gem Tier 3). The chosen form determines which default attack is granted and can be changed freely; it does not affect the ability to shapeshift into other forms using shapeshift skills.

Each form grants certain inherent bonuses:

{| class="wikitable"
|+ Shapeshift form bonuses
|-
! Form !! Skill archetype !! Bonuses !! Default attack
|-
| Bear || Uses slams and fire attacks ||
* +10 to Armour per level
* 30% of Armour also applies to Elemental Damage
* Gain an Endurance Charge for every 15 Rage you spend
| {{sl|Maul}}
|-
| Werewolf || Uses cold attacks, mark skills, and summons wolf pack minions ||
* Drop to all fours after moving, granting 30% increased Movement Speed while not Sprinting
| {{sl|Shred}}
|-
| Wyvern || Uses ranged fire and lightning attacks ||
* 50% increased stun threshold
* 50% increased elemental ailment threshold
* 50% faster start of energy shield recharge
| {{sl|Rend}}
|}

Bear form gains an Endurance Charge for every 15 Rage spent. This can be converted into Frenzy Charges instead using {{psl|Resonance}}.

While in Werewolf form, moving continuously for approximately 1 second or using sprint will cause the character to drop onto all four legs. Doing so grants 30% increased movement speed while not sprinting, even while stationary. Using any Werewolf skill will cause you to go onto two hindlegs.

### Feral
Feral is a keyword effect that allows Shapeshift skill to be used with any martial weapon. Dual wielding is prohibited while you have Feral.

## Gems
A list of gems with the Shapeshift gem tag:

### Skill gems
{{Gem table
|where = items.class_id IN ("Active Skill Gem", "Meta Skill Gem")
  AND skill_gems.gem_tags HOLDS "Shapeshift"
|gem_tier = 1
}}

### Support gems
{{Gem table
|where = items.class_id IN ("Support Skill Gem")
  AND skill_gems.gem_tags HOLDS "Shapeshift"
|gem_tier = 1
}}

## Related unique items
{{Drop enabled unique item table
|where= items.stat_text LIKE "%shapeshift%" 
OR items.stat_text LIKE "%Bear%skill%" OR items.stat_text LIKE "%Werewolf%skill%" OR items.stat_text LIKE "%Wyvern%skill%"
OR items.stat_text LIKE "%Feral%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
|inherent_skills=1
}}

## Related passive skills
These passive skills are related to Shapeshifting:
### While shapeshifted
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%while_shapeshifted%"
}}

### Other conditions
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%shapeshift%"
  AND passive_skill_stats.id NOT LIKE "%while_shapeshifted%"
}}

### Paths Not Taken passive skills
The following passive skills are exclusive the Oracle with The Unseen Path allocated:
{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "oracle_%" AND passive_skills.stat_text > ""
  AND (passive_skill_stats.id LIKE "%shapeshift%")
|large=1
|stat_text=1
}}

### Ascendancy passive skills
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%shapeshift%"
  OR passive_skills.name = "Demonic Possession"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0b|
* Commanding minions to use a skill while you are shapeshifted no longer reverts you to human form, except for channelled command skills.
}}
{{Version history table row|0.3.0|
* Demon Form, granted by the Demonic Possession Notable Passive Skill, no longer disables your weapons or has its own weapon set.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
