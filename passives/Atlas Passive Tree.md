# Atlas Passive Tree
source: https://www.poe2wiki.net/wiki/Atlas_Passive_Tree
last_edit: 2026-12-15T01:01:57Z
categories: Atlas

The Atlas Passive Tree or Atlas Passive Skill Tree consists of passive skills that affect the Atlas endgame, whether by improving item drops and mob quality or adding new rewards and mechanics to encounters.

__TOC__

## Mechanics
The Atlas passive tree consists of a large main tree and several side trees tied to specific encounter mechanics.

Point for the main tree can be acquired by defeating the map bosses of maps with Ancient Modifiers, which spawn a Precursor Relay that can be interacted with to gain one Atlas passive skill point. Special maps in the Precursor Fortress grant additional passive points when completed. Maps with Ancient Modifiers can primarily be found inside the Precursor Fortress, which can also be made to appear in other areas.

Points for the side trees can be acquired by completing the maps with their encounter mechanics near their hub area.

Defeating a pinnacle boss will grant 3 points for their respective tree. The exception to this is the Expedition tree, where points are only obtained by defeating each of the Expedition bosses, granting 6 for each one.

There is no limit to the number of passive points you can get for the Atlas passive tree, making it possible to fully allocate every passive.

Keystone passives on the Atlas tree have options for which bonus to receive from the passive, which can be changed freely. It is currently not possible to unallocate, respec, or disable Atlas passive points.

Atlas passives higher up on the main tree will only apply to maps of a minimum area level. There are also sections of the main Atlas tree that are locked behind completing specific areas or bosses. Some Atlas passives on the side trees cannot be allocated until their respective quest is completed.

## List of main Atlas passive tree nodes
### Small
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.name NOT LIKE "%Mastery%"
  AND passive_skill_stats.id NOT LIKE "%pinnacle_boss%"
  AND passive_skills.atlas_sub_tree IS NULL
  AND passive_skills.is_notable = false
  AND passive_skills.is_keystone = false
}}

### Notable
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.name NOT LIKE "%Mastery%"
  AND passive_skill_stats.id NOT LIKE "%pinnacle_boss%"
  AND passive_skills.atlas_sub_tree IS NULL
  AND passive_skills.is_notable = true
}}

### Keystone
{{Query base passive skills
|q_where=passive_skills.is_atlas_passive = true
  AND passive_skills.is_starting_node = false
  AND passive_skills.name NOT LIKE "%Mastery%"
  AND passive_skill_stats.id NOT LIKE "%pinnacle_boss%"
  AND passive_skills.atlas_sub_tree IS NULL
  AND passive_skills.is_keystone = true
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Core Atlas Tree Has been completely recreated with the existing bonuses combined into a significantly smaller number of nodes. In addition, some nodes that increased difficulty have been turned into multi-choice nodes allowing these difficulty increases to be optional. The number of points required to fully allocate the new tree is 75. Our intention here was to reduce the time it takes to complete the tree, with most players completing it at approximately the same time as killing the Pinnacle boss of the fortress.
* Points for the Core Atlas Tree now only come from maps with Icons in the fortress or quest objectives. There are a lot more points available than points required meaning that the vast majority of these maps are optional. The previous mechanics that involved completing fortress maps for you in order to give you points have been removed, allowing you to complete your tree quickly while still having the bonuses from these maps available to complete later.
* Defeating League Pinnacle Bosses now award 3 Atlas Passive Points from their relevant Atlas Passive Tree (previously 6), Expedition is not affected by this change.
}}
{{Version history table row|0.5.5|
* Added a notification for when you have received Atlas Passive Skill Points.
}}
{{Version history table row|0.5.1|
* Added an additional 24 Passive Skills to the top section of the Atlas Passive Tree, particularly affecting individual biomes.
* Fortress Towers, Gateways, Enigma Chambers, and Halls now award more Atlas Passive Skill Points. Players who have already completed these areas will be granted the additional Passive Skill Points upon logging in.
* (Hotfix 8) Reduced the Destabilisation reduction on the Fate of the Vaal Passive Tree to 1% per Small Passive (from 2% per).
}}
{{Version history table row|0.5.0b|
* (Hotfix 2) To alleviate concerns about sustain of Waystones from Map Bosses, specifically when playing in higher tiers, we have added the following bonuses to the Atlas Passive Skill Tree:
** Atop the World now also grants 10% increased Quantity of Waystones dropped by Map Bosses.
** Pathkeepers now grants 15% increased Quantity of Waystones dropped by Map Bosses (from 10%).
** Archaeological Interest now also grants 10% increased Quantity of Waystones dropped by Map Bosses.
** Valuable Paths now also grants 10% increased Quantity of Waystones dropped by Map Bosses.
* These bonuses have been deployed server-side only and will be invisible until a later patch.
}}
{{Version history table row|0.5.0|
* On completion of your first tower, a Fortress will rise from the earth
* Maps inside the fortress grant one or more passive points for the Atlas Passive Tree. This entirely replaces the previous method of gaining Atlas Points.
* The Atlas Tree has been significantly expanded with over 300 nodes. After completing all the maps inside the fortress, you will gain enough passive points to fully allocate the Atlas Tree.
* As the entire atlas tree can be fully allocated, there is no need to allow respecialisation for it any more. Multi-choice nodes on the tree can be changed between options at any time.
}}
{{Version history table row|0.4.0|
* Added an Atlas Passive Tree for the Rise of the Abyssal Content.
}}
{{Version history table row|0.3.0|
* Atlas Passive Trees no longer affects the difficulty of the content, and has been changed to purely affect the content in the Maps on the Atlas.
* The Arbiter of Ash Atlas Passive Skill Tree has been removed, and some of the bonuses have become inherent to The Arbiter of Ash's drops.
* Added a Uber version of The Arbiter of Ash Boss fight, which requires the new Calamity Fragments to access. These are obtained from Citadel Bosses, but only once you've allocated the maximum number of points in your Boss Atlas Passive Tree, ensuring those Citadels are at their highest difficulty.
* Acquiring Map Boss Atlas Passive points has been adjusted. These are now obtained by:
** Slaying a Map Boss in an area level 79+ Map that has at least 6 Modifiers.
** Slaying a Map Boss in an area level 80+ Map that has at least 6 Modifiers.
** Slaying a Anomaly Map Boss in an area level 79+ Map that has at least 6 Modifiers.
** Slaying a Citadel Map Boss in an area level 79+ Map that has at least 6 Modifiers.
** Completing the Pinnacle of Flame Quest.
}}
{{Version history table row|0.2.0g|
* Reduced the number of Corrupted Nexus' you need to complete your Atlas Passive Tree. Each Corrupted Nexus now grants 5 skill points allowing you to complete this task much faster.
* Atlas Passive Skill Points have been retroactively granted. There are a few scenarios where you will have fewer Atlas Passive Skill Points after the patch. In this case, your Atlas Skills have been reset.
}}
{{Version history table row|0.2.0|
* Upon reaching the Nexus you will begin the task of cleansing the source of Corruption. Complete this task and receive Crystalline Shards that you can use to obtain Atlas Passive Skill points.
* The first 5 different Unique Maps you complete each now grant 2 Atlas Passive Skill points, for a total of 10 points.
* Removed chances for Waystones to drop a Tier higher from the Atlas Passive Tree, and lowered the amount of Waystone Quantity available on the Atlas Passive Tree.
* Reduced the Power of Notables on the league specific Atlas Passive Trees for acquiring Logbooks, Breach Splinters, Simulacrum Splinters and an Audience with the King.
* Added support for Azmerian Spirits and Rogue Exiles to the Atlas Passive Tree.
* Added more Notable Passives and reworked some existing ones to make the available choices more interesting.
* The Deadly Evolution Atlas Keystone has been replaced by a new Keystone called Ecological Shift which causes your Maps to have 40% more chance to contain Random Extra Content, and 20% less number of Monster Packs in your Maps.
* Can now obtain 40 Atlas Passive Skill points (previously 30).
* The Crumbling Walls Atlas Notable Passive now has 10% chance for an additional Breach (previously 15%), 3% chance for three additional Breaches (previously 5%) and 1% chance for ten additional Breaches (previously 2%).
* The Extreme Archaeology Notable Atlas Passive no longer causes Monsters to spawn with 20% of their Life missing.
* The Frantic Invasion Atlas Notable Passive now has 50% increased Quantity of Breach Splinters dropped by Breach Monsters in your Maps (previously 75%).
* The Grasping Hands Atlas Notable Passive now has 30% more Clasped Hands (previously 50%) and Clasped Hands in your Maps have 20% chance to be guarded by a pack of Magic monsters (previously 25%).
* The Interdimensional Assault Atlas Notable Passive now has Breaches in your Maps have 10% increased Monster Density (previously 15%).
* The Ominous Portents Atlas Notable Passive now causes Ritual Favour in your Maps to have 100% increased chance to be Omens (previously 50%).
* The Rising Pyre Atlas Notable Passive now has Breaches in your Maps have 25% increased Monster Density (previously 40%).
}}
{{Version history table row|0.1.1|
* The Radiant Waystones Atlas Notable Passive now provides +15% chance for Map Bosses to drop a Waystone of the current tier or higher (previously 25%).
* The small Map Boss Waystone Chance Passives now provide +6% chance for Map Bosses to drop a Waystone of the current tier or higher (previously 10%).
* The "I'm not afraid of you!" Delirium Atlas Passive Skill now grants "Delirium Bosses in your Maps drop 100% increased Simulacrum Splinters" (previously 50%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Endgame}}

{{sister|poewiki=Atlas Passive Skill Tree}}
