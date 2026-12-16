# Verisium Remnant
source: https://www.poe2wiki.net/wiki/Verisium_Remnant
last_edit: 2026-12-11T13:30:45Z
categories: Encounters, Expedition, Newly released content

{{New content|0.5.0}}
{{for|the skill mechanic and associated gem tag|Remnant}}

Verisium Remnants, also known as Runic Remnants or simply Remnants, are a type of encounter. They are generally found as part of an Expedition encounter, but can also appear as individual encounters that function differently, which served as the main league mechanic of the Runes of Aldur league.

## Mechanics
Verisium Remnants have a chance to appear as individual encounters in maps. They have a lower chance to spawn on their own than as part of a Kalguuran Expedition, in which multiple can appear. They are large chunks of rock inscribed with runes, guarded by a pack of monsters. Pulsing blue Verisium veins can be found in the surrounding terrain. Once the nearby monsters are killed, the remnant can be interacted with, revealing the number of runes it can be inscribed with. However, one or more slots will already have a rune. Remnants spawn with 2 to 8 slots based on area level, though remnants with 9 or 10 slots can appear very rarely.

Clicking on the "Runeshape Combinations" icon will open an interface that lets you inscribe a runeshape combination into the remnant. Each combination grants a specific reward when you complete the remnant encounter, but it also adds modifiers to the enemies that will be in that encounter. The available options will depend on the rune that's already been filled, which cannot be changed. There are 32 rune types and hundreds of valid combinations.

In campaign areas, remnants may also include a bonus reward that drops on completion, such as currency or itemized runes. In a party, all party members will receive bonus rewards if they were present during the encounter.

Once the runeshape combination has been chosen, the remnant can be activated, raising nearby defeated monsters and summoning new ones while also empowering them or unleashing skills. Longer runeshape combinations will spawn additional waves of monsters. The remnant will apply its modifiers to summoned monsters in order, starting with the first two runes, then adding the next rune in the combination on the subsequent wave. Once all the waves of monsters have been defeated, you can click "Shatter Remnant" to collect the rewards from the encounter.

Completing a Verisium Remnant encounter for the first time will unlock the Runeshape Tome interface, which can be opened with {{key press|B}} by default.

Liquid Verisium can be used on a remnant to reroll the type(s) and number of its pre-filled runes, as well as select a random runeshape combination. In maps with a “All Verisium Remnants have at least X rune slots” modifier, Liquid Verisium rerolls that minimum number of runes. 

### Expedition
{{main|Expedition}}
Remnants can also be found as part of Expedition encounters. A detonated remnant will apply the effect of one of its runes to monsters unearthed by subsequent explosions in the detonation chain. The player can fill the remnant with a runeshape combination before starting the encounter; if no combination was selected, a random one will be chosen.

## Rewards
Remnant encounters drop Verisium and other crafting components used for Runeforging.

Specific runeshape combinations can grant exclusive runes, alloys, and fluxes, as well as Kalguuran gems. Some of these items are unlocked after completing Farrow's quest in specific Acts.

### Basic rewards
{{Drop enabled item table
|where= (items.help_text LIKE "%verisium%" AND items.name NOT LIKE "%Starlit Ore%" AND items.name NOT LIKE "%Triskelion%") 
|large=1
|drop_level=1
|help_text=1
|orderby= items.drop_level, items.help_text
}}

### Runeshape rewards
#### Runes
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND items.is_drop_restricted = True 
  AND items.drop_text LIKE "%remnant%"
|large=1
|drop_level=1
|augment_stats=1
|augment_limit=1
|orderBy = items.metadata_id ASC
}}

### Kalguuran gems
{{main|Kalguuran gem}}

#### Other
{{Drop enabled base item table
|where = (items.class_id NOT IN ("SoulCore", "Active Skill Gem", "Support Skill Gem")
  AND items.is_drop_restricted = True
  AND items.drop_text LIKE "%remnant%"
  AND items.drop_text NOT LIKE "%Blackjaw%"
  AND NOT (items.help_text LIKE "%verisium%" AND items.name NOT LIKE "%Starlit%" AND items.name NOT LIKE "%Triskelion%") )
  OR items.name LIKE "%Alloy" OR items.name LIKE "% Flux%"
|large=1
|drop_level=1
|description=1
|orderBy = items.metadata_id ASC
}}

## List of runic modifiers
{|class="wikitable sortable"
!Rune name || Effect 
|-
|Adaptive Rune || Adaption 
|-
|Arcane Rune || Extra Energy Shield
Trigger a Stunning nova when Energy Shield is depleted
|-
|Bloodletting Rune || Life Leech
Cannot have Life Leeched from
Inflicts Corrupted Blood on Hit 
|-
|Bond Rune || Rare Monsters may transfer a Mod on death 
|-
|Cold Rune || Extra Cold Damage 
|-
|Celestial Rune || Chance for a Fire Explosion on Death
Chance for a Cold Explosion on Death
Chance for a Lightning Explosion on Death 
|-
|Cyclonic Rune || Chance to inflict Exposure on Hit
Armour Break on Hit
Wither on Hit 
|-
|Death Rune || Slain Monsters may merge into stronger Monsters 
|-
|Earth Rune || Conjures Earthly Spires 
|-
|Electrocuting Rune || Extra Lighting Damage
Lighting Damage Electrocutes
Shocked Ground Trails 
|-
|Fire Rune || Extra Fire Damage
|-
|Lightning Rune || Extra Lightning Damage
|-
|Life Rune || Shared Life
|-
|Momentum Rune || Increased Movement Speed
Movement Speed Cannot be Slowed below base
|-
|Moon Rune || Conjures moon beams
|-
|Oath Rune || A Monster summons Allies
Protected by Runic Ward
|-
|Power Rune || Upgrades all other Runic Modifiers on the Remnant to a more powerful and rewarding variant 
|-
|Prismatic Rune || Always Shock
All Damage can Shock
All Damage can Chill
All Elemental Resistance
Damage gained as a Random Element
|-
|Protective Rune || Periodically gain Verisium Proximity Shields 
|-
|Rage Rune || Periodically Enrage 
|-
|Rebirth Rune || Chance to Rebirth on death
|-
|Sky Rune || Conjures Elemental Tornados
|-
|Soul Rune || Union of Souls 
|-
|Stone Rune || Armoured
Increased Stun Threshold
Earthly Prison
|-
|Tempest Rune || Cannot be Shocked or Chilled
All Damage can Shock and Chill
|-
|Tidal Rune || Conjures Tidal Waves 
|-
|Time Rune || Slain Monster may respawn as a higher Rarity
|-
|Toxic Rune || Chance to Poison on Hit
Chance for Toxic Volatiles on death
All Damage from Hits can Poison 
|-
|Vision Rune || Reflects Curses
Chance to Reflect Shock
Chance to Reflect Chill 
|-
|Volcanic Rune || Extra Fire Damage
All Damage can Ignite
Burning Ground Trails 
|-
|Ward Rune || Protected by Runic Ward 
|-
|Wisdom Rune || Increased Experience 
|}

## List of runeshape combinations
## List of verisium remnant exclusive monsters
* Cecaelian Angler
* Cecaelian Crab
* Cecaelian Ravager
* Dezzic Bombardier
* Dezzic Burstbug
* Dezzic Nettler
* Dezzic Soldier
* Krell Fleshgounger
* Krell Skullcrawler
* Krell Throatgnasher
* Starlit Bladeflesh
* Starlit Defiler
* Starlit Faceless
* Starlit Grotesque
* Starlit Harvester
* Starlit Nymph
* Starlit Pincerflesh
* Starlit Reaperflesh
* Starlit Statuesque
* Ylth Eater
* Ylth Grabber
* Ylth Spewer

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* The Modifier provided to Monsters from the Oath Rune in Remnant encounters has been adjusted. The Monster that receives the Oath Rune effect is no longer immune to damage, instead now receiving an increased amount of Ward and uses less of its Ward to summon Minions. The Rarity bonus the Oath Rune grants to Monsters has also been increased.
* Added a new Runeshape recipe to Expedition Remnants found in Logbooks that provides 10 Chaos Orbs.
}}
{{Version history table row|0.5.4|
* Remnants now randomly choose which Rune slot will propagate to further Monsters in Expeditions and Grand Expeditions, rather than randomly which Rune will propagate based on each recipe.
* Added a highlight to the Rune that will be propagated upon completing a Remnant in the Runeshape Recipes list.
}}
{{Version history table row|0.5.3|
* The maximum number of Remnants in a Grand Expedition now increases per Waystone Tier, with the highest number of Remnants possible to be found in Tier 15+ Maps.
* The Runic Modifiers on Monsters granted by Runic Inscriptions now improve the rewards of the Monsters more significantly. These have in most cases been doubled, in some cases significantly more.
}}
{{Version history table row|0.5.2|
* Significantly improved the rewards from Remnant Encounters Tier 14 Maps and above. Many of the 3 slot runic inscriptions no longer appear at these levels, or have a reduced chance to appear from Tier 10 Maps onwards.
* Bond Rune in Remnant Encounters has been changed. It still causes Rare monsters in each wave to transfer Modifiers on Death, however it now spawns fewer Rare Monsters overall (especially when paired with a Power Rune) but the number of Modifiers the Rare Monsters can have goes up per wave.
* The Prismatic Rune in Remnant Encounters no longer provides Always Shocks to Monsters, and the resistances granted to Monsters by this has been reduced. It also now provides All Damage contributes to Flammability and Ignite Magnitude to Monsters. The damage gained as a random element benefit has been removed, but this is still present when Empowered by a Power Rune.
}}
{{Version history table row|0.5.1|
* The waves created by the Tidal Rune during Remnant Encounters no longer knock you back.
* (Hotfix 3) The Hinekora's Lock remnant crafting option has been temporarily disabled.
* (Hotfix 4) Fixed a bug where the Hinekora's Lock runic inscription reward was guaranteed in some circumstances. As a result, this outcome has been re-enabled.
}}
{{Version history table row|0.5.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Runes of Aldur}}
{{Navbox Expedition}}
