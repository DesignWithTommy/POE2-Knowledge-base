# Delirium
source: https://www.poe2wiki.net/wiki/Delirium
last_edit: 2026-12-11T12:58:34Z
categories: Articles needing updates, Delirium, Encounters

{{Update|reason=Changes from 0.5}}
{{Keyword infobox|ContainsDelirium}}
Delirium is a type of map encounter. Upon approaching a Delirium mirror, the entire zone becomes covered in a grey fog that summons monsters and empowers them. Monsters summoned or empowered by the fog have a chance to drop liquid emotions.

__TOC__

## Mechanics
{{Keyword infobox|FracturingMirror}}
Maps that contain a Delirium encounter will spawn a Delirium Mirror near the starting area of the map. Walking through the mirror will cause the Delirium fog to spread outward in a ring shape. While in the fog, additional Delirium monsters will spawn, and existing {{c|magic|Magic}} and {{c|rare|Rare}} monsters may gain Delirium modifiers. The Delirium fog also adds Fracturing Mirror that shatter and summon a pack of Delirium monsters when approached. 

The deeper you go into the fog, the more Delirious the encounter will be, causing more monsters to appear, buffing monsters with more damage and additional Toughness, and improving their item drops.

During a Delirium encounter, a meter will appear indicating progress in the encounter; the main bar indicates how much of the map is covered in the fog, the bottom marker shows how deep you are in the fog, and the top markers show how deep you need to go into the fog to find a special Fracturing Mirror. The rightmost part of the meter indicates where the map boss is.

The Delirium encounter will end if you step out of the fog for more than 5 seconds. Delirium fog is paused temporarily while no players are in the area or while facing certain other encounters or the map boss, indicated by the meter turning black. It is also possible to end the Delirium encounter early by pressing the button on the bottom right. The button will not appear in maps that have a permanent Delirium effect.

The Delirium fog will flow in the direction of the map boss.

### Fracturing Mirror Shards
{{Keyword infobox|FracturingMirrorShard}}
Fracturing Mirror Shards are special types of Mirror Shards that have additional effects. The top part of the meter will show how deep in the fog you need to go to find them, but the type of Mirror Shard that will spawn will be a mystery until it is found.

The effects of the Mirror Shard depend on its color:
* Escalation (Blue?): Add an additional Delirium modifier to a Rare monster.
* Escalation (Teal?): Temporarily pauses the Delirium fog.
* Escalation (Purple): Summons stronger "Pure" variant of Delirium monsters and causes all regular mirror shards to summon Pure delirium monsters.
* Orange (Deceptive): Summons a Delirium boss (Omniphobia, Fear Manifest or Kosis, The Revelation)
* Red (Deceptive): Opens a portal to Loathsome Mire

Capricious Mirror Shards can appear after I see your true nature now! is allocated:
* (Orange) Summon a random map boss
* (?) Spawn a Grand Mirror

### Loathsome Mire
Occasionally, a mirror shard will spawn a portal that goes to a side area called Loathsome Mire. Once entered, you will need to find the exit to leave the place. The area is very large and will continuously spawn Delirium monsters to attack the player. A large amount of ground is covered in muck that applies a stacking debuff that deals physical and chaos damage over time while standing on it. The muck will flow in the direction of a large island containing an Unethical Offering interactable, when touched will drop a Distorted Amulet or Twisted Amulet with two random instilled notables and will stop monsters from spawning and open a portal to the exit.

### Delirium scaling
{{Keyword infobox|Delirious}}
The exact effects and scaling of Deliriousness are currently unknown. However, it appears to grant a scaling amount of increased damage, less damage taken (Toughness), and extra item rarity to monsters.

Deliriousness scales up as you move further out from where the mirror was, capping out at 100%. Map bosses will always be 100% Delirious, regardless of distance. Fog covered maps can have up to 200% Deliriousness.

Maps covered in Delirium fog have a baseline Deliriousness, as displayed on the map.

### Grand Mirror
{{Keyword infobox|DeliriumGigaMirror}}
When defeating a map boss in a Delirium encounter, there is a chance it will add a Grand Mirror to a nearby map. A map containing a Grand Mirror will duplicate the map's boss.

Once the map bosses are defeated, by interacting with the Grand Mirror, you can choose a map to cover that map and several connected maps in Delirium fog, which causes those map to contain a permanent Delirium encounter. They have a baseline Deliriousness starting at 10%, and killing Rare and Unique monsters in fog covered maps in these maps will increase Deliriousness for all fog covered maps in the same group. Delirious percentage caps out at 200%, though the number of Delirium monster packs cap at 100%.

For the first quest Grand Mirror, you will only be able to target the nearby mountain map to add the fog to. All other Grand Mirrors will allow you to add the fog to most uncompleted map on the Atlas, spreading to 10 nearby maps.

Delirium fog cannot spread to maps that grant Atlas passive points (for the main or side trees).

### Simulacrum
When the Deliriousness of the fog covered maps reaches 100%, one of the maps will transform into a Simulacrum. Using a Simulacrum item, you can also manually apply it to a map with 100% Deliriousness to transform it into a Simulacrum.

The Simulacrum is a 7-wave gauntlet that has you face off against Delirium monsters with increasing Deliriousness. Completing the Simulacrum rewards you with a page=Raven's Reflection, the key used to access the pinnacle boss, The Raven Trickster.

## Related items
{{Drop enabled item table
|where= (items.stat_text LIKE "%Delirium%" OR items.name LIKE "%Simulacrum%" OR items.name LIKE "%Simulacrum Splinter%") AND items.name NOT LIKE "%Distilled %"
|large=1
|drop_level=1
|stat=1
}}

### Liquid emotions
{{main|Liquid Emotion}}
Liquid Emotions are a currency item type obtained as a reward from Delirium encounters. They can be used on a {{c|rare|Rare}} jewel to add a guaranteed crafted modifier. Alternatively, a set of three liquid emotions can be instilled into amulet or a Raven-Touched item to give it an enchantment that allocates a notable passive from the passive skill tree.

## Related atlas passive skills
The following atlas passive skills are related to delirium:
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.atlas_sub_tree = "Delirium"
}}

## Version history
Prior to version 0.4.0, it was possible to instill waystones with up to 3 Liquid Emotions, adding an enchantment to a waystone. Maps enchanted this way have a permanent Delirium fog that persist throughout the entire map at a static Deliriousness percentage determined by the combination of Liquid Emotions. When Delirium is added this way, it is not possible to end the Delirium fog. Liquid Emotions cannot be obtained in these kinds of maps. However, Delirium monsters can still be encountered and will drop Simulacrum Splinters.

{{Version history table header}}
{{Version history table row|1.0.0|
* Simulacrum Splinter drops are no longer withheld until the end of Delirium Encounters.
}}
{{Version history table row|0.5.5|
* The amount of maps the Delirium Fog spreads to from a Grand Mirror has been reduced to 10 (previously 8-14 in lower-Tier Maps, and 10-16 in high-Tier Maps).
* The number of Delirium Monster Packs no longer scales higher beyond 100% Deliriousness.
}}
{{Version history table row|0.5.3|
* Simulacrum Maps are no longer spawned immediately when spreading Delirium fog on the Atlas. Instead, they are now spawned when reaching 100% Deliriousness in the fog bank.
* Maps with Fog on the Atlas now have their special Mirror Shards shown on the Delirium Progress bar, with a player distance indicator and slight visual changes to indicate the player is in fog anywhere in the map. This is purely a visual change.
* The scaling of Delirium Fog has been halved to make Delirium not as difficult when encountering it early in the Endgame. To make up for this, Delirium Tablets now scale the effect of the Delirium Fog when using multiple Tablets, including Maps with Grand Mirrors or those within Fog Banks. When using three Delirium Tablets the scaling will be at its previous value.
* Improved Delirium Pure Escalation shards, these will now enhance all normal shards to release Pure Emotion Delirium Monster packs, as opposed to just the special Shards that were on the Bar. You can now also see when these shards are enhanced as they are imbued with a purple glassy energy.
* Added additional Monsters to the Loathsome Mire.
* Summoning Circle encounters now pause Delirium Fog. It is paused when starting the encounter, and paused again when defeating the boss spawned by the Summoning Circle.
* Further reduced the toughness scaling on specifically Normal and Magic Monsters in Delirium to be identical to Rares.
* Fixed a bug preventing normal Shards spawning above 150% Delirious depth. This accounted for at least thirty packs of monsters.
* Fixed a bug that prevented Delirium Elites from spawning as Rares or Magic Monsters.
* Fixed an issue where Delirium fog would sometimes not spread to the correct number of Maps.
}}
{{Version history table row|0.5.2|
* Halved the amount of Toughness that Unique Enemies in the Fog gain during Delirium Encounters.
* Halved the amount of Increased Damage that Normal, Magic and Rare Enemies in the Fog gain during Delirium Encounters.
* Delirium Shards on the Bar now spawn when you get to the correct depth, as opposed to slightly earlier. They also now placed better when spawning to be less likely to be directly on the players location.
* Delirium Mirror Shards spawned from hitting depth targets on the Bar no longer persist after a Delirium encounter ends.
* Reduced the damage of the Electric Lightning Flail skill used by Delirium Monsters with the Scatter Storm Modifier.
}}
{{Version history table row|0.5.1|
* Delirium Fog can no longer spread to Maps that grant Atlas Passive Skills.
}}
{{Version history table row|0.5.0|
* New Storyline: An ancient Trickster God has been unleashed, spreading madness across Wraeclast. Do you dare to uncover his origins and confront your darkest fears? See https://pathofexile2.com/ancients#delirium for more details.
* There is now a hub area "The Withered Willow" for Delirium to the south-west of your starting location on the Atlas. The maps around this location all contain Deliriums, and give you points for the Delirium Atlas Passive Tree.
* After breaking a Delirium mirror, there is now a progress bar showing how deep you are in the fog, and how long you have until the fog clears. The start of the Delirium bar represents your initial location at the Delirium mirror, the end of the Delirium bar represents the location of the map boss.
* There are now a set of new Delirium Encounters that can be seen on the Delirium bar. Reaching certain depths will cause coloured mirror shards to appear. Walking into the mirror shards will break them, activating the new encounters.
* The direction of the map boss can be observed by looking at the fog effect. Moving in the direction of the fog will always lead you to the map boss.
* Map bosses in Delirium will always be 100% delirious.
* The damage and life bonus given to monsters from Delirium has been reduced.
* Added 5 new Elite Delirium Monsters
* Added a new sub-area: Loathsome Mire.
* The Loathsome Mire drops two new Amulet base types that grant two instilled notables at the cost of either -1 suffix or -1 prefix.
* Completing Delirium Mirrors now has a chance to spawn Grand Mirrors on the Atlas on a nearby map. Grand mirrors create a duplicate of the map boss in the affected map. Killing both map bosses will unlock a new atlas mechanic: The Trial of Madness
* After triggering the Trial of Madness, fog will spread from a map of your choosing on the Atlas including a locked Simulacrum. While inside the fog, the entire map is Delirious starting at 10%. Killing Rare monsters and the Map boss increases the Deliriousness of all maps in the fog. On reaching 100% the Simulacrum will become available. Deliriousness can continue to be increased up to 200% delirious.
* Rare and Unique monsters in Delirious maps have a set of new Delirious modifiers giving them strange new abilities.
* Map bosses of Delirious Maps can additionally drop a new set of 3 Potent emotions that can be used to craft new powerful modifiers on Jewels that are not available in the normal Jewel mod pool. These emotions can also be used to instill a set of 16 new Passive Tree Notables that are not normally available on the passive tree.
* Simulacrum has been updated, and is now a 7-wave encounter.
* Completing a Simulacrum will now give you a key to face the new Delirium Pinnacle Boss
* There is new set of 10 Ancient Emotions that can drop if unlocked by the Atlas Tree which can be used to craft Timelost Jewels. There are also 3 Ancient Potent emotions that can be used to craft new powerful modifiers on Timelost Jewels that are not normally available in the mod pool.
* Some non-amulet Delirium Uniques now drop with the Raven-Touched modifier allowing them to be instilled.
}}
{{Version history table row|0.4.0|
* Waystones can no longer be instilled using Liquid Emotions.
* Improved the visuals of Delirium fog and added a radius around the player that improves clarity further, this radius has less of a desaturation effect and makes the fog thinner.
* Delirium no longer has the reward bar indicator, instead Delirium monsters have a chance to drop Liquid Emotions.
* Delirium Bosses have a guaranteed Liquid Emotion drop and an increased chance to drop higher tier Liquid Emotions.
}}
{{Version history table row|0.3.1|
* Fixed a bug preventing Fracturing Mirrors from spawning in Delirium.
}}
{{Version history table row|0.3.0|
* Currently, access to most Pinnacle Content requires the same key at the easiest, and most difficult version of the content. This creates a negative feeling where at lower difficulties, instead of wanting to run the content, you're often better off just selling it to someone who can run it at maximum difficulty.
* To address this, each content (excluding The Arbiter of Ash) will now drop Splinters, which will not form into singular Items. Instead of using the singular, combined item in the Realmgate, you can now just bring your Splinters. Upon inserting the splinters into the Realmgate, an interface will appear allowing you to pick your difficulty, each with a different entry cost.
* As a result of this change, the corresponding Atlas Passive Trees no longer affects the difficulty of the content, and has been changed to purely affect the content in the Maps on the Atlas.
}}
{{Version history table row|0.2.0g|
* Increased the amount of Item Rarity per depth in Delirium encounters. It increases to approximately 2.5 times what it was before.
* The Delirious percentage scaling with waves in Simulacrum has been reduced. Each wave now adds 5% Delirious (previously 10%), up to a maximum of 75% at Difficulty zero (previously 100%), and 115% at Difficulty 4 (previously 140%).
* Many Simulacrum modifiers have had the benefits they provide to Delirium Monsters reduced.
* Delirium splinter drop rates have been increased by +80%.
}}
{{Version history table row|0.2.0e|
* Delirium encounters now last approximately 2.5 times longer.
* The front of the Delirium Fog can now continue expanding while doing other mechanics, though the back of the fog will still pause. This prevents scenarios where you pause the fog while on the edge of it and accidentally end the Delirium.
* Strongboxes now pause Delirium fog when they are opened, in addition to the pause they already had on completion.
}}
{{Version history table row|0.2.0|
* Extra content, such as Breach, Delirium, Expedition and Ritual, now start spawning further away from The Ziggurat Refuge.
* Delirium Encounters in Maps now reward 1 Simulacrum Splinter each time a reward type is filled.
* Simulacrum Splinters can now be obtained through Delirium Encounters in all Map Tiers, with the amount scaling up per Map Tier.
* The base number of Monsters spawned in Delirium Encounters has been reduced, and the number that emerge by touching Fracturing Mirrors has been greatly increased.
* Reduced the intensity of the fog in Delirium encounters.
* Breach and Delirium encounters are now considered complete when you open the Clasped Hand or Delirium Mirror.
}}
{{Version history table row|0.1.1|
*Added dedicated 2D art for Waystones that are instilled with layers of Delirium.
* Objects such as Delirium Shards can no longer be pushed by other Monsters.
* Delirium Monsters are no longer untargetable during their emerge animation, as a result they should no longer push you during this.
}}
{{Version history table row|0.1.0f|
* Fixed a bug where Rare monsters could pause Delirium mist for an extended period of time, even before touching the Mirror of Delirium. This could result in opening a mirror and having no monsters spawn, or the mist not expanding fully. In addition, Delirium mist is now paused for 10 seconds when opening a Strongbox (previously 5).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Delirium}}
{{Navbox Endgame}}

{{sister|poewiki}}
