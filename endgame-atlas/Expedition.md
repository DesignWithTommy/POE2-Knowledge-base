# Expedition
source: https://www.poe2wiki.net/wiki/Expedition
last_edit: 2026-12-11T12:57:35Z
categories: Encounters, Expedition, Pages with broken keywords, Pages with script errors

{{Keyword infobox|ContainsExpedition}}

Expedition is a type of encounter. Expedition encounters appear as an ancient Kalguuran burial site containing markers and Verisium Remnants surrounding a Detonator. The player will need to place down a chain of explosives around the burial sites to unearth monsters and treasures. Expedition encounters appear starting from Act 4.

Using an Expedition Logbook, you can chart out islands to the ocean to find new areas to perform more Expeditions, including larger Grand Expeditions.

## Encounter
In areas containing an Expedition encounter, you will find a a detonator surrounded by multiple markers and remnants. The player will be given a limited number of explosives to place down. The explosives must be placed within a certain distance from the detonator or the previously placed explosive. Each explosive will have a radius indicated with a green circle which shows what markers come under its effect. After planting the explosives, the player may press the detonator to start the chain of explosives, unearthing different things at various markers in the vicinity of the explosions. Once most of the monsters that were summoned by the explosion is killed, the next explosive in the chain will be detonated. 

There are four Markers that indicate three possible interactions to occur during the explosion:

* Chests: Markers with the Triskelion banner unearth chests that contain random items. The rarity of the chest is indicated by the color of the associated marker.
* Monsters: Monster markers, indicated with a double red flag, unearth monsters. The size of the marker indicates their rarity.
* Remnants: Large chunks of Verisium inscribed with runes. When detonated, remnants summons waves of monsters empowered by runes.

In high tier maps with Face the Past allocated, Expedition encounters have a chance to spawn an an underground area called the Tomb of the Fallen Knight. The area contains the boss Styrn, Fallen Knight of Aldur.

### Remnants
{{Keyword infobox|ContainsExpedition2}}
{{main|Verisium Remnant}}
Verisium Remnants are large chunks of Verisium partially inscribed with runes. Before beginning the encounter, they can be inscribed with a runeshape combination to determine the reward that can be obtained from them. When you place an explosive over a remnant, the game will open a menu that shows the possible runeshape combinations to add to the remnant. If you begin the encounter without choosing a runeshape combination, it will choose one randomly.

Upon detonating a remnant, it will summon waves of enemies to defend it. Each of the runes inscribed to the remnant will empower monsters or create hazards in order from left to right. The number of waves a remnant spawns is based on the length of the remnant, equal to the number of runes minus one. Once all waves have been cleared, the remnant can be shattered to gain the chosen reward, as well as some Verisium and the occasional Crests for Runeforging.

Each detonated remnant will apply the effect of one of its runes to monsters summoned by subsequent explosion in the explosion chain. The rune that will be transferred to monsters is highlighted in the runeshape combination.

Verisium Remnants can also appear as individual encounters in maps.

### Vaal relics
{{Keyword infobox|ExpeditionVaalRelic}}

Vaal relics are similar to remnants and apply their modifiers to anything unearthed by the explosive that destroys the relic or any subsequent explosives, but unlike remnants their modifiers cannot be altered. Vaal relics are only found in "Frigid Bluffs" Grand Expeditions or as a modifier on Expedition Tablets.

### Verisium sentries
{{Keyword infobox|ExpeditionSentinel}}

Verisium sentries are untargetable entities can be unearthed using explosives, based on Sentinels. Once unearthed, they will follow the character and apply a runic modifier to monsters it empowers throughout the area, affecting up to a specified total Power of monsters. Verisium sentries require the {{psl|Buried Ambition}} notable to be allocated to appear, and additional sentries can be added through Expedition Tablet modifiers.

## Grand Expedition
Grand Expeditions are a special type of Expedition encounters that can be found in the ocean areas revealed by an Expedition Logbook. A map containing a Grand Expedition consists of a single large Expedition encounter with extra explosives (15). Along with the usual markers from regular Expeditions, they will contain additional interactables that can be blown up summon special monsters, modify subsequent explosions, or reveal hidden areas. The map is complete once all the monsters from the explosions have been killed.

### Locations
Underground areas contain additional loot. They are marked on the map with icons and have to be destroyed with explosives like remnants. Underground areas contain an interactable that unlocks Runeforging for specific types of Kalguuran unique items. The Journey to the East can also be found in underground areas, which can be given to Dannig in Ruins of Kingsmarch to unlock the ability to craft a Loreweave.

{| class="wikitable"
! Expedition maps !! Possible underground areas !! Special Feature (X Marked)
|-
| Barren Atoll || Hidden Aquifer
Sulphur Mines
Smuggler's Den || Crates of Gold
|-
| Bleached Shoals || || 
|-
| Craggy Peninsula || Hidden Aquifer || ?
|-
| Exhumed Ruins || || 
|-
| Frigid Bluffs || Hidden Aquifer
Sulphur Mines || Bosses encased in ice
|-
| Grazed Praerie || Rancid Nest
Stale Crevice || Imprisoned Azmeri Spirit
|-
| Lush Isle || Hidden Aquifer
Sulphur Mines
Rancid Nest || Arohongui Totems (Currency)
Karui Totems
|-
| Moor of Fallen Skies || || 
|-
| Scorched Cay || Gilded Deposit
Sulphur Mines || Sulphite Stalagmite (Item Rarity)
Karui Totems
|-
| Sloughed Gully || || 
|-
| Stagnant Basin || || 
|}

### Interactables
{| class="wikitable sortable"
! Image
! Interactable
! Location(s)
! Effects
|-
| 
| Oil Derrick
| 
| Increases the radius of the placed explosive and subsequent ones
|-
| 
| Karui Totem
| Lush Isle
| Unearthed monsters gain 200% increased Experience gained
|-
| 
| Beast Skin
| Lush Isle
| Monsters have +30% chance to spawn Coalesced Corruption
|-
| 
| Bosses encased in ice
| Frigid Bluffs
| Spawns additional map bosses from a pool:
* Tetzcatl, the Blazing Guardian
* Zekoa, The Headcrusher
* Etc.
|}

## Rewards
{{:Verisium Remnant}}

### Miscellaneous
{{Drop enabled item table
|where= (items.name LIKE "%Starlit%Ore%" OR items.name LIKE "%Triskelion%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|drop_level=1
|stat=1
|help_text=1
|orderby= items.drop_level, items.help_text
}}

## Related atlas passive skills
Expedition Atlas Tree
{{AtlasTree|expedition|width=1000}}
The following atlas passive skills are related to expedition:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.atlas_sub_tree = "Expedition"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The collision on the Dormant Burrower objects in Grand Expeditions has been removed so that they no longer block access to other parts of the area in the Sloughed Gully.
}}
{{Version history table row|0.5.5|
* Farrow, Dannig, and Expedition content is now available in the Atlas as a core mechanic, including in Standard League. You can now continue to find Expeditions in the game from Act 4 onwards.
* Increased Kalguuran Expedition density increases the amount of Chests, Monster Flags, and Verisium Remnants within the Expedition site.
* Expedition Uniques can now be placed in the Unique Item Stash Tab in all Leagues.
* Areas can now contain more than one Expedition.
* Monsters can now have Runic Modifiers added to them by multiple Verisium Sentries.
}}
{{Version history table row|0.5.4|
* Added an Expedition Atlas Passive Skill Tree. You can earn Atlas Passive Points for this by defeating each Boss in The Grand Expedition questline.
* Grand Expeditions now have 1 to 2 Expedition Map Modifiers applied to the area. The following new Grand Expedition modifiers have also been added:
** Increased number of Runic Monster Markers
** Runic Monsters are Duplicated
** Area contains additional Remnants
* Remnants now randomly choose which Rune slot will propagate to further Monsters in Expeditions and Grand Expeditions, rather than randomly which Rune will propagate based on each recipe.
* Added a highlight to the Rune that will be propagated upon completing a Remnant in the Runeshape Recipes list.
* The chance for Runic Monsters from Expedition and Grand Expeditions to be Rare now correctly scales with increased to Monster Rarity and Rare chance.
* (Hotfix 3) Removed a hidden 50% increased Monster Rarity per Remnant completed in Area modifier that applied to Grand Expeditions.
** (Hotfix 3) The Gaining Traction Expedition Atlas Passive now provides 50% increased Monster Rarity per Remnant Completed in Area. This will visually display as 25% until a future patch.
}}
{{Version history table row|0.5.3|
* The maximum number of Remnants in a Grand Expedition now increases per Waystone Tier, with the highest number of Remnants possible to be found in Tier 15+ Maps.
* Grand Expedition chests have been greatly improved:
** All the basic Weapon and Armour chests have been removed. Now you should find an abundance of Chests which drop Currency, Unique Items and Waystones. Additonally there are now mysterious chests that drop regular items and trinket chests both of which drop items with a very high Rarity bonus.
** You can now place 15 Explosives (from 20) in a Grand Expedition to reduce the length of the encounter, combined with the higher value chests and increased number of Remnants your decisions will also be more important.
* The Runic Modifiers on Monsters granted by Runic Inscriptions now improve the rewards of the Monsters more significantly. These have in most cases been doubled, in some cases significantly more.
}}
{{Version history table row|0.5.0|
* Expedition Remnants have been changed into the Remnants from The Runes of Aldur league.
* New Endgame Story: Set out on an expedition with Farrow to explore the Ocean as you investigate the tombs of fallen Kalguurans and challenge them to earn remarkable rewards. Seek out the crater of a fallen star, a meteor of pure Verisium, from which you hope to forge objects of immense power... if you can defeat what awaits you there.
* There is now a hub area "The Ruins of Kingsmarch" for The Runes of Aldur to the south-east of your starting location on the Atlas.
* The Logbook mechanic has been changed into an Ocean Exploring mechanic. Using logbooks now unveils a section of the ocean with a variety of islands to explore.
* Many new underground areas have been added that can be uncovered during expeditions.
* Many new islands have been added with new Grand Expeditions (previously known as logbooks).
* Medved, Vorana and Uhtred join Olroth as the 4 Faction Leaders available to fight on new Islands that you can discover in the Ocean.
* Defeating Olroth will give you a key that you can use to access the new Pinnacle Boss for The Runes of Aldur.
* Expedition League has been temporarily disabled on Standard leagues due to the integration with The Runes of Aldur. This will be reintegrated into Standard after The Runes of Aldur is over.
* The Recombinator has been disabled. The Omen of Recombination has been removed. Existing Omens of Recombination will be deleted upon logging in.
* Expedition Explosives now wait to explode until most of the monsters unearthed by the previous Explosive have been killed.
* You can now use currency from your stash to purchase items from Expedition Vendors.
* Expedition NPCs no longer offer special crafting for artifacts.{{Undocumented}}
}}
{{Version history table row|0.3.0|
* Currently, access to most Pinnacle Content requires the same key at the easiest, and most difficult version of the content. This creates a negative feeling where at lower difficulties, instead of wanting to run the content, you're often better off just selling it to someone who can run it at maximum difficulty.
* To address this, each content (excluding The Arbiter of Ash) will now drop Splinters, which will not form into singular Items. Instead of using the singular, combined item in the Realmgate, you can now just bring your Splinters. Upon inserting the splinters into the Realmgate, an interface will appear allowing you to pick your difficulty, each with a different entry cost.
* As a result of this change, the corresponding Atlas Passive Trees no longer affects the difficulty of the content, and has been changed to purely affect the content in the Maps on the Atlas.
* Olroth, Origin of the Fall no longer spawns in Logbooks.
* The Detailed Records Expedition Notable Passive Skill now provides +1 to Level of Expedition Logbooks found in your Maps, and Expedition Logbooks found in your Maps always have 4 Implicit Modifiers (previously 3). It no longer provides 30% increased Quantity of Logbooks dropped by Runic Monsters in your Maps.
* Party members can no longer fruitlessly attempt to open Expedition portals.
* Fixed a bug where Expedition encounters could not generate in the Mire Map.
}}
{{Version history table row|0.2.0g|
* Expedition Magic and Rare chests now have the same base balance as other endgame Magic and Rare chests.
* Normal expedition chests have also been improved.
* We also fixed a bug where Increased Chest Item Rarity from Expedition Remnants was not multiplying correctly with the Chest Item Rarity the chest already had. These Remnants will now have a greater effect.
* Buffed the rewards from most Expedition Remnant mods.
* Expedition Remnant upside modifiers have generally been buffed.
* Several Expedition Remnant downsides have been adjusted.
* The Expedition Remnant modifier that caused Monsters to have 100% chance to Avoid being Chilled, Frozen, Ignited, and Shocked has been replaced with a new modifier that increases their Elemental Ailment Threshold.
* Two new Expedition Remnant upside modifiers have been added, these can be found in Map areas.
}}
{{Version history table row|0.2.0|
* Extra content, such as Breach, Delirium, Expedition and Ritual, now start spawning further away from The Ziggurat Refuge.
* A new crafting mechanic called Recombination has been added to Expedition, which allows you select mods on two items, hoping to get the best elements of each on a single item. As you select more mods, the chance of success decreases. If you are not successful, the items will be destroyed. This will be unlocked as you complete your first Expedition, and requires artifacts found during the Expedition to fuel it.
}}
{{Version history table row|0.1.1|
* Removed the level requirement to access Expedition Vendors.
* Rarity of items in Expedition Vendor shops now increases with shop level, so shops generally have more rare items at higher levels. This doesn't affect existing shops, and you will need to use a reroll currency to generate shops with the improved rarity.
}}
{{Version history table row|0.1.0e|
* The Ground Laser and Ground Lightning abilities used by the Runed Knight in Expedition Encounters now deal substantially less Damage.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Expedition}}
{{Navbox Endgame}}

{{Sister|poewiki}}
