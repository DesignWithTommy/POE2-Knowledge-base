# Version 0.1.0d
source: https://www.poe2wiki.net/wiki/Version_0.1.0d
last_edit: 2026-12-10T00:55:28Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Versions

{{version
| before                 = 0.1.0c
| patch                  = 0.1.0d
| patchdate              = December 12, 2024
| after                  = 0.1.0e
}}

## Patch notes
These are the official patch notes for Path of Exile 2 version 0.1.0d released by Grinding Gear Games.

{{blockquote top}}
### General Improvements and Changes
* Passive Block chance now applies to blockable hits from all directions, as opposed to just hits from in front.
* Player size is now set to Zero units while dodge rolling instead of One unit.
* Some smaller monsters can now be pushed while dodge rolling. This includes monsters such as the Adorned Beetles in Keth.
* Inscribed Ultimatums and Djinn Baryas now display whether you will obtain Ascendancy Skill Points upon completing the Trial of Chaos or Trial of the Sekhemas respectively.
* Removed World Map Pins for encounters that were not from specific locations in Areas. ie. From Monster drops.
* Improved attack in place behaviour.
* Rain of Arrows and Firestorm now have a hit-rate limit to prevent cases of them absolutely obliterating very large bosses. This will have little to no impact outside of boss fights with very large hitboxes.
* Leech has been buffed.
* Boneshatter now more reliably hits your target.
* The duration of Armour Break has been increased to 12 seconds (previously 6).
* To improve performance, Incinerate now creates circular areas of ignited ground instead of segments.
* Added CTRL+Click shortcut to open the Currency Exchange at the appropriate NPCs.
* Added a button to travel to the Trial of Chaos on the world map.
* Added art for Close Combat Support.
* Added 2D art for the Defiance of Destiny Unique Amulet.
* Added "Ascendancy Skill Points" as a keyword, which details how sets of Ascendancy Points are obtained.
* Added search functionality for Gemcutting and vendor inventories when using a controller. Keybinds for searching Stash on a controller have also been updated.
* Added Gemcutting restrictions option for Gamepad.
* Added suggested Supports for Time of Need.
* Updated the suggested Supports for Bonestorm.
* Added an option for opening the Trade website to the main menu for consoles.
* Runes now sell to vendors for more Gold.
* Updated art for Reserved Life and Mana.
* Updated the description on Runes to clarify that once socketed they cannot be replaced.
* Auras and Curses that affect ally or enemy resistances now display values in the Skill popout panel.
* Tweaked the audio of the Kiwi Pets, Chimera Pet, and Baby Crowbell Pet to reduce their impact in town areas.
* Updated the wording on the Invoker's "...and Protect me from Harm" Ascendancy Passive Skill to clarify its functionality.
* Updated the description on Hexblast to clarify that it only detonates a single Curse per Enemy in its radius.
* Updated the description on Fiery Death Support to clarify that the Supported Skill does not need to kill the ignited enemy itself.
* Reduced the defenses provided to monsters by the Magma Barrier modifier.
* Walking Goliaths no longer use their suicide attack if they are Rare.

### Trigger Gems and Energy Gain
* Trigger gem energy gain was not in the right place and it was far too easy to use ailments to trigger spells. One problem with the previous system is that if we balanced it to make triggering happen in boss fights then the triggering would happen far too often during clearing. In order to address this we are now making "Monster Power" part of the calculation for energy gain. This means that it's far easier to trigger skills from Unique Monsters than it is from normal monsters, but you also hit many more normal monsters when fighting. Another issue was using low level skills with unconditional ailment applications such as Flame Wall to ignite enemies for triggering. In order to make the source of the ignite matter we are making the energy gain be dependent on the strength of the ignite. We have also rebalanced all energy gain across the board.

### Ultimatum Changes
* Generally improved balance across the board with Ultimatum monsters, bosses and modifiers. Mostly targeting outliers that were too difficult and bringing them in line.
* The monster density of Ultimatum encounters has been made more consistent.
* Stormcaller Runes, Blood Globules, Heart Tethers and Impending Doom rings no longer spawn while a player is on a lift or near the altars in the Vaal Soul Core room.
* Fixed a bug where Player Minions could get stuck at the top of the lift in the Trial of Chaos.

### Bug Fixes
* Fixed a bug where non-reviving Minions were spawning a Remnant from the Grim Feast Buff when dying in your presence.
* Fixed a bug Infernalists with the Pyromantic Pact Ascendancy Passive Skill allocated were considered to be on Low Infernal Flame if they were at 50% of Maximum Infernal Flame or lower, instead of 35%.
* Fixed a bug where the world map icon for Candlemass in Cruel was not updating correctly.
* Fixed a bug where you could be unable to upgrade Gems despite satisfying the Attribute Requirement by having the Adaptive Capability Gemling Legionnaire Ascendancy Passive Skill allocated.
* Fixed a bug where Fiery Death Support was not dealing damage correctly.
* Fixed Infusion Support Gems on Herald skills applying the gain damage as extra elemental damage to all attacks instead of just the damage from the Herald skill
* Fixed a bug where Expedition encounters could fail to generate in the Decay Map.
* Fixed a bug where Quality on the Sacrifice Skill was causing Minions to Revive 0-5% more slowly, instead of more quickly.
* Fixed a bug where the exit portal for the final boss in Trial of the Sekhemas did not visually display upon killing the boss.
* Fixed a bug where socketed Skills you didn't meet the requirements for were missing their name in the Skills menu when using a controller.
* Fixed a bug where the Elemental Storm skill granted by the Stormweaver's Tempest Caller Ascendancy Passive Skill could sometimes place the storm underneath you.
* Fixed a snapshotting bug with the "Loads an Additional Bolt" Crossbow modifier.
* Fixed a bug where the Contagion Skill was not spreading Poison.
* Fixed a bug where Tempest Bell could become invisible.
* Fixed a bug where NPCs were missing their name labels in Hideouts when using a controller.
* Fixed a bug where signing into a guest account on PlayStation 5 could delete your friends list in-game.
* Fixed a bug where you could sometimes be unable to enter your hideout on PlayStation 5.
* Fixed eight instance crashes.
* Fixed six client crashes.
* Fixed a client crash that could occur on Xbox.
* Fixed three client crashes that could occur on PlayStation 5.
{{blockquote bottom}}

## Hotfixes
The following hotfixes were deployed after the 0.1.0d patch.

### Hotfix 1
These are the patch notes for hotfix 1.

{{Blockquote top}}
* Cast on Critical Strike now also cares about the Damage of the hit when determining how much energy to gain to prevent the use of high-crit low level skills, this should mean using lower hit frequency skills that hit harder are also now much stronger for this.
{{Blockquote bottom}}

### Hotfix 2
These are the patch notes for hotfix 2.

{{Blockquote top}}
* Fixed a bug which prevented the elevator at end of The Trial of Chaos from working to access the Trialmaster 
* Fixed a bug which could prevent the Portal from appearing on Floor 4 of Trial of the Sekhemas.
{{Blockquote bottom}}

### Hotfix 3
These are the patch notes for hotfix 3.

{{Blockquote top}}
* Fixed two instance crashes.
* Fixed a bug where Summon Raging Spirits failed to cleanup on death when they were killed on the same frame they were created.
{{Blockquote bottom}}

### Hotfix 4
These are the patch notes for hotfix 4.

{{Blockquote top}}
* Fixed a bug where the Arbiter Atlas Tree notable stats weren't correctly applying to the area.
{{Blockquote bottom}}

### Hotfix 5
These are the patch notes for hotfix 5.

{{Blockquote top}}
* Fixed a bug where The Trail of Corruption quest in Act 2 could fail to progress when clearing the Sandstorm if you disconnected during its animation. Those who were progression blocked by this should be able to use the marker to trigger this event again.{{Blockquote bottom}}

## References
{{Reflist|refs=

}}
