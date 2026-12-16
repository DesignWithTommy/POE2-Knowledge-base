# Shrine
source: https://www.poe2wiki.net/wiki/Shrine
last_edit: 2026-07-12T11:07:13Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Encounters

{{Keyword infobox|Shrine}}

Shrines (also known as Precursor Artifacts) are a type of encounter. Shrines empower monsters within its presence with Shrine buffs or Shrine effects. Defeating the monsters surrounding the Shrine and interacting with it will temporarily grant the Shrine buff to the player.

Shrine buffs usually last 45 seconds by default. You can remove a shrine buff early by right clicking on its buff icon in the top left corner.

Shrines start appearing in the endgame, though certain Act areas such as Shrike Island will contain shrines.

## List of Shrines
{{ShrineTable}}
{{ShrineRow
 | name		    = Meteoric Shrine
 | description	= You gain Damage as Fire Damage and Meteors rain down around you.
 | help_text    =
 | status_icon	= Fire Shrine
 | effect1	    = Gain 50% of Damage as Extra Fire Damage
}}
{{ShrineRow
 | name		    = Freezing Shrine
 | description	= You gain Damage as Cold Damage and freezing shards fire around you in a spiral.
 | help_text    =
 | effect1	    = Gain 50% of Damage as Extra Cold Damage
}}
{{ShrineRow
 | name		    = Tempest Shrine
 | description	= You gain Damage as Lightning Damage and bolts strike the ground around you
 | help_text    =
 | status_icon	= Lightning Shrine
 | effect1	    = Gain 50% of Damage as Extra Lightning Damage
}}
{{ShrineRow
 | name		    = Gloom Shrine
 | description	= You gain Damage as Chaos Damage and slain enemies can explode dealing Chaos Damage based on their maximum Life.
 | help_text    =
 | effect1      = Gain 25% of Damage as Extra Chaos Damage
 | effect2      = Enemies you Kill have a 100% chance to Explode, dealing a quarter of their maximum Life as Chaos Damage
 | status_icon	= Skeletal Shrine
}}
{{ShrineRow
 | name		    = Acceleration Shrine
 | description	= You have increased Skill and Movement Speed.
 | help_text    =
 | effect1	    = 60% increased Skill Speed
 | effect2	    = 40% increased Movement Speed
}}
{{ShrineRow
 | name		    = Divine Shrine
 | type		    = Spell
 | description	= You cannot be Damaged
 | help_text    =
 | effect1      = Cannot be Damaged
}}
{{ShrineRow
 | name		    = Seeking Shrine
 | description	= You have increased Rarity of Items Found.
 | help_text    =
 | effect1	    = 100% increased Rarity of Items found
 | status_icon	= Greed Shrine
}}
{{ShrineRow
 | name		    = Massive Shrine
 | description	= You have increased Life and Defences.
 | help_text    =
 | effect1      = 50% increased maximum Life
 | effect2      = 100% increased Global Defences
}}
{{ShrineRow
 | name		    = Replenishing Shrine
 | description	= You are regenerating Life and Mana.
 | help_text    =
 | effect1	    = Regenerate 10% of Mana per second
 | effect2	    = Regenerate 10% of Life per second
}}
{{ShrineRow
 | name		    = Enlightening Shrine
 | description	= You gain increased Experience.
 | help_text    =
 | effect1	    = 100% increased Experience gain
 | status_icon	= Lightning Shrine
}}

{{ShrineRow
 | name		    = Resistance Shrine
 | description	= You have additional Resistance to Elemental Damage
 | help_text    =
 | effect1      = +50% to all Elemental Resistances
 | effect2      = +10% to all maximum Resistances
}}
{{ShrineRow
 | name		    = Diamond Shrine
 | description	= You always deal Critical Hits
 | help_text    =
 | effect1	    = Always deals Critical Hits
}}

|}

## Related atlas passive skills
The following atlas passive skills are related to shrines:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.stat_text_raw LIKE "%Shrine%"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.2|
* An effect is now played on characters when gaining a Shrine buff.
}}
{{Version history table row|0.5.0|
* Halved the Damage as Extra buffs granted from the following shrines: Freezing Shrine, Gloom Shrine, Meteoric Shrine, and Tempest Shrine.
* The base duration of all Shrines is now 45 seconds.
}}
{{Version history table row|0.2.0h|
* Disabled the Greed and Corruption Shrines.
* Adjusted the damage timing on Meteoric Shrine to match visuals.
* Adjusted the buff durations for the following Shrines to 60 seconds: Meteoric, Freezing, Tempest and Gloom.
* Adjusted the buff durations for the following Shrines to 90 seconds: Acceleration, Seeking, Massive, Replenishing, Enlightening, Resistance and Diamond.
* Increased the rate at which the Diamond and Divine Shrines could spawn.
}}
{{Version history table row|0.2.0f|
* Shrines are now easier to click on.
* Adjusted the frequency and damage of the ice shard spiral volley from Shrines.
}}
{{Version history table row|0.2.0|
* Fixed a bug where the Greed Shrine buff was granted by an Avarice Shrine. In all instances this should now be referred to as a Greed Shrine.
}}
{{Version history table row|0.1.1|
* A number of Maps now have 50% more chance to contain Shrines.
* Maps that are only exclusively found in Biomes containing Citadels now have 50% more chance to contain Essences, Strongboxes and Shrines.
* Improved the highlightability/clickability of Shrines.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}
{{sister|poewiki}}
