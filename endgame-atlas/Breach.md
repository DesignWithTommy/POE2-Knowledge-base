# Breach
source: https://www.poe2wiki.net/wiki/Breach
last_edit: 2026-12-08T17:18:56Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Breach, Encounters

{{Keyword infobox|ContainsBreach}}
Breach is a type of map encounter. Breaches are tears in reality that summon Hiveborn monsters from another dimension.

## Mechanics
Initially, only Unstable Breaches can be found in the wild. Inside a Breach Stronghold, you can also find Breach Hive encounters, and larger Hive Fortress encounters near the center of the fortress. Certain Atlas passives can cause Breach Hives to appear in maps outside of Breach Fortresses.

### Unstable Breaches
Unstable Breaches appear as purple hands emanating energy. When touched, the Breach will begin to expand and summon Hiveborn monsters. Hiveborn monsters are confined within the Breach circle.

When an Unstable Breach is opened, a meter will appear indicating the encounter status, shown as a two overlapping bars. Your goal is to fill up the lighter bar by killing Hiveborn monsters before the brighter section fills up that bar and collapse the Breach prematurely. If you manage the completely fill the bar, when the brighter section fills up the meter, the Breach will become stabilised and summon more Rare Hiveborn monsters, in waves of 5 at a time. Once all the Rare monsters have been killed, the Breach will collapse and end the encounter.

Occasionally, after killing all the Rare monsters, the Breach may summon Vruun, Marshal of Xesht instead of collapsing. If this happens, the Breach will collapse after Vruun is killed.

Once the Breach encounter ends, whether prematurely or not, it will drop items from the Breach encounter at the player's location.

### Breach Stronghold
Breach Strongholds are a type of biome on the Atlas. They require a page=Breachstone to reveal a cluster of maps in the area which all contain a Breach Hive or Breach Fortress encounter.

### Breach Hive
Breach Hives are large stabilised Breaches surrounded by organic walls. When you approach these walls, they will burn away. There are also numerous fissures that burst and burn away walls in a large area, which can detonate nearby fissures to create a chain reaction. At the center of the Breach Hive, there will be a button that lets you summon Ailith and begin the mission where you need to protect Ailith from waves of Hiveborn enemies until she can perform a ritual to destroy the Breach Hive.

Ailith's health is split into sections, and the amount of damage she takes depends on the power of the enemy that hits her. If Ailith's health is fully depleted, the encounter is failed. Once the encounter begins, walking near the walls will no longer destroy them, but some walls will be randomly destroyed as the waves progress.

When starting the encounter, multiple purple flames will spawn near Ailith, which can be activated to unleash various abilities to help defend her:
* Heal Ailith: Restores some of Ailith's health bar.
* Give Ailith a Shield: Protects Ailith from taking damage for a duration.
* Gain an Enhanced Flame: Grants a buff to your character that deals significant damage over time to nearby enemies and destroy nearby walls.
* Create a Wall of the Dreamer's Flame: Creates a long purple flame wall that deals significant damage over time enemies it touches.
* Freeze and Hinder the Hiveborn: Temporarily inflicts nearby Hiveborn with {{stl|Freeze}} and {{stl|Hinder}} over a large area.
* Bombard the Hiveborn: Summons a hail of meteors to attack the Hiveborn, dealing area damage for a long duration.

Breach Hives can also be randomly added to nearby maps after completing any Breach encounter in a map while Reactive Hiveseeding is allocated.

### Hive Fortress
Hive Fortresses are special maps near the Hive Colony that contains a gigantic Hiveborn structure. Inside the Hive Fortress are multiple Hiveborn monsters and several "Grasping Coffers" chests, which have a small chance to contain wombgifts. You will need to make your way into the center of fortress to start the encounter.

Hive Fortress encounters work like their smaller Breach Hive counterparts, but with more waves. In addition, more purple flames will spawn between waves. Up to 6 flames can be held at a time, so it's recommended to use them liberally.

In addition to purple flame skills found in regular Hive encounters, there are skills specific to fortresses:
* Destroy the Hive walls around Ailith: Optionally destroys the walls that funnel monsters towards Ailith. This skill is removed if not used by wave 4.

These require certain Atlas passives or Breachstone modifiers to use:
* Spawn Magic Monsters: Spawns an additional pack of magic monsters and adds 2 packs of magic monsters to future waves.
* Spawn It That Was Tul and It That Was Esh: Spawns the pair of Breach bosses.
* Increase Monster Potency: Increases Breach monster effectiveness.
* Creates a zone that upgrades Monster Rarity: Creates a field effect around Ailith that upgrades the rarity of monsters that enter it.
* Spawns an additional Pack with a Rare Monster at the start of each wave
* Spawns 2 additional Packs of Magic Monsters at the start of each wave

Once all the waves have been completed, you will need to escape the Hive Fortress. Several passageways will be blocked off as you leave, and the core will release a map-wide pulse of energy that deals some damage. These waves will not cause you to become heavy stunned while sprinting. Once you leave the Fortress, the map is completed and all rewards from the encounter will drop.

### Hive Colony
The Hive Colony is a special map that leads to an encounter with It That Was Tul and It That Was Esh.

### Pinnacle boss
Tul and Esh drop a Breachlord Sac, which can be used at the Monastery in the Dreamer's chambers to access the Pinnacle boss of Breach - Xesht, We That Are One.

## Rewards
Breach encounters grant Hiveblood and wombgifts used for crafting with the Genesis Tree, as well as Breach Splinters used to create page=Breachstones.

## Related items
{{Drop enabled item table
|where= items.name NOT LIKE "%Catalyst" AND (items.stat_text LIKE "%Breach%" OR items.drop_text LIKE "%Breach%" OR items.name LIKE "%Breachstone%" OR items.name LIKE "%Breach Splinter%")
|large=1
|drop_level=1
|stat=1
}}

### Catalysts
{{main|Catalyst}}
Catalysts are currencies that can be obtained from the Genesis Tree. They add quality effects to jewellery or jewels to increase the modifier magnitudes of specific types of modifiers.

## Related atlas passive skills
Breach Atlas Tree
{{AtlasTree|breach|width=1000}}
The following atlas passive skills are related to breach:

{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.atlas_sub_tree = "Breach"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* When stabilising an Unstable Breach, it now spawns the Rare Monsters in waves of 5, instead of spawning them all at once.
}}
{{Version history table row|0.5.3|
* Increased the number of Maps that spawn in Breach Strongholds. The size of the Stronghold in the infinite Atlas should now be approximately the same size as the one encountered near the Ziggurat.
* Improved the user experience when consuming Breach Fruits in large quantities. You can now Ctrl+Click the button that normally births a Wombgift to activate the cursor into a mode where you can rapidly click all the Wombgifts in your inventory and drop the items.
* Adjusted the Modifiers that are applied to Maps in a Breach Stronghold when using an additional Breachstone with the Tear Open the Rift Breach Atlas Passive Skill:
** The Modifier to Ailith Skill Damage can no longer roll.
** Modifiers to the chance to find specific Wombgift types can no longer roll.
* Added the following new Modifiers:
** All Monsters spawned in Breach Hives are at least Magic.
** Ailith can create Dreamer's Sight. A new skill which creates a zone that upgrades the Rarity of Monsters that enter it.
** Ailith can create Otherworldly Nemesis. A new skill which adds an additional Pack with a Rare Monster to the start of each wave.
** Ailith can create Xesht's Fervour. A new skill which increases the Effectiveness of all monsters spawned in the Breach Hive.
* Additionally the Ailith Skill which previously spawned a small amount of Magic Monsters now adds 2 Packs of Magic Monsters to the start of each wave.
}}
{{Version history table row|0.5.1|
* The constant damaging wave after a Hive Fortress starts collapsing no longer knocks you down while Sprinting.
* Additional Rares spawned when an Unstable Breach stabalises will now always spawn, regardless of if Vruun is going to spawn or not. Vruun will now spawn after all the rares are killed.
* Breach Monster density now correctly increases the number of monsters in the Breach. This now stacks additively with Pack Size, relevant descriptions will be updated in a future patch.
}}
{{Version history table row|0.5.0|
* New Breach Storyline: Travel to the Monastery of the Keepers, the hallowed halls of the Keepers of the Flame, and discover The Genesis Tree, stolen from the enemy and gifted to the Keepers by the Dreamer himself. For more information see: https://pathofexile2.com/ancients#breach
* There a new Hub Area, "The Monastery of the Keepers" to the south of your starting location on the atlas. The maps around this location all contain Breach encounters. Completing these maps gives you points for the Breach Atlas Tree.
* The Breach Atlas Passive Tree has been completely revamped with many new nodes and existing nodes changed.
* Starting a breach now shows a progress bar that indicates how long you have until the breach will close as well as how much time killing monsters is extending the life of the Breach.
* Reaching 100% on this bar will begin a new mechanic: A Stabilised Breach. A stabilised breach will spawn new challenges at its starting point.
* Added new Boss to Stabilised Breach: Vruun, Marshal of Xesht
* Added new crafting System: The Genesis Tree
* The Genesis Tree allows consuming of Wombgifts and Hiveblood to create Rings, Amulets, Belts and Currency.
* Nodes on the Genesis Tree can be allocated to affect what items will be crafted
* New Nodes are unlocked by using Wombgifts
* Added 6 new Ring base types that can be exclusively crafted from the Genesis Tree
* Added 4 new Amulet base types that can be exclusively crafted from the Genesis Tree
* Added 4 new Belt base types that can be exclusively crafted from the Genesis Tree
* Added a new set of Caster and Minion mods that can be crafted onto Rings and Belts using the Genesis Tree
* Catalysts can no longer drop from Monsters, these are now solely obtained from the Genesis Tree.
* Added a new set of 12 Catalysts that can add new quality modifiers to Jewels.
* Killing monsters in a Breach now drops Hiveblood and Wombgifts and Breachstone Splinters.
* Breachstone splinters turn into a special wombgift when fully stacked. This can be turned in at the Genesis Tree to create a page=Breachstone.
* New Breach Domains now spawn on the Atlas. Using a Breachstone will reveal the maps inside the domain allowing you to enter them.
* Maps inside the breach domain contain a new encounters: Breach Hives, Sky Hives and Sky Fortresses.
* Breach Hives have a series of walls that can be burned by walking through them. Each wall destroyed will increase the number of monsters in the encounter which can be started in the center.
* Sky Hives are a new area in which the Breachlords have constructed fortresses that you will need to assail. Sky hives contain a challenging multi-wave encounter in which you will need to defend Ailith while she closes the domain. Ailith will gain a series of abilities that can be triggered during the encounter with various effects.
* Fortresses are a new area with a new pair of bosses, Tul and Esh. Defeating Tul and Esh will give you a key to access the existing Breach Pinnacle boss.
}}
{{Version history table row|0.3.0|
* Currently, access to most Pinnacle Content requires the same key at the easiest, and most difficult version of the content. This creates a negative feeling where at lower difficulties, instead of wanting to run the content, you're often better off just selling it to someone who can run it at maximum difficulty.
* To address this, each content (excluding The Arbiter of Ash) will now drop Splinters, which will not form into singular Items. Instead of using the singular, combined item in the Realmgate, you can now just bring your Splinters. Upon inserting the splinters into the Realmgate, an interface will appear allowing you to pick your difficulty, each with a different entry cost.
* As a result of this change, the corresponding Atlas Passive Trees no longer affects the difficulty of the content, and has been changed to purely affect the content in the Maps on the Atlas.
}}
{{Version history table row|0.2.0g|
* Breach Splinter drop rates have been increased by +50%.
}}
{{Version history table row|0.2.0f|
* Breach hands now can drop Breach Splinter at all levels. This amount starts low and increases with area level, similar to splinter drops from monsters.
}}
{{Version history table row|0.2.0|
* Extra content, such as Breach, Delirium, Expedition and Ritual, now start spawning further away from The Ziggurat Refuge.
* The number of Monsters spawned from Breaches has been reduced.
* A higher percentage of the total number of Breach monsters spawned are now spawned earlier in the encounter.
* Reduced the number of small Breach chests found.
* Breach Splinters can now be obtained from Breaches in all Map Tiers, with the amount scaling up per Map Tier.
* Breach and Delirium encounters are now considered complete when you open the Clasped Hand or Delirium Mirror.
* The chance for Breach Rings to drop has been greatly reduced.
}}
{{Version history table row|0.1.1|
* Reduced the number of monsters and small chests from Breaches by 15%.
}}
{{Version history table row|0.1.0e|
* Lowered the baseline monster density of Breach Encounters, primarily by reducing the frequency of the "Elite" monsters appearing.
* Fixed an inconsistency in the different types of packs that could spawn during Breach Encounters, you should now see more different types of Monsters appearing on an area to area basis.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Breach}}
{{Navbox Endgame}}
{{sister|poewiki}}
