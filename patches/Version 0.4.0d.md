# Version 0.4.0d
source: https://www.poe2wiki.net/wiki/Version_0.4.0d
last_edit: 2026-02-10T07:38:19Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Versions

{{version
| before                 = 0.4.0c
| patch                  = 0.4.0d
| patchdate              = January 14, 2026
| after                  = 0.4.0e
}}

## Patch notes
These are the official patch notes for Path of Exile 2 version 0.4.0d released by Grinding Gear Games.

{{Blockquote top}}
### Fate of the Vaal League Changes and Improvements
* Players who die during the Architect or Atziri boss fights in Atziri's Temple can now respawn in a new instance of the Temple with most other content removed, similar to how endgame maps work.
* Improved the Holten league mechanic placement variance and re-enabled Energized Crystals.
* Atziri's Chambers now correctly connects to any room placed next to it.
* The Temple now requires a minimum of 1 room placed each run before opening. This is to ensure players don't accidentally open the Temple before placing rooms and better guide new players in their first Temple. You can bypass this restriction by holding Ctrl while clicking on the Run Temple button. Gamepad users will instead get a confirmation prompt that they must agree to.
* Added user feedback on the Temple Map for if a room is completed or unreachable.
* The Temple map screen mod list now shows the list of mods applying to the current temple if opened from inside a temple.
* Updated the information on rooms when hovered in the Temple Map to show possible upgrades.
* Added description text to Atziri's Chambers to clarify how to unlock the room.
* Updated the Temple Destabilisation keyword to clarify random vs room completion destabilisation.
* Fixed a bug where some monsters inside the Vaal Temple were not receiving the intended amount of Monster Effectiveness
* Fixed a bug where transcendent limbs could be kept after dying.
* Fixed a bug where non-Temple owners could see dropped Temple Medallions, despite being unable to interact with them.
* Fixed a bug where Unique reliquary displays found in the Temple could not be opened while playing in couch co-op.
* Fixed the maximum medallion check for couch co-op, preventing players from picking up medallions if the Temple owner has the maximum amount.

### General Changes
* The character sheet now displays how much item armour, evasion and/or energy shield you have.
* Skills which reserve spirit now display their final, modified spirit reservation on the skill information popout.
* Added buff names to the buff hover information on enemies.
* Passive Skill Tree Notable Anointment displays no longer require the player to first pickup a Distilled Emotion. These can be viewed by holding ALT when hovering a notable passive on any character.
* Adjusted the damage of the following bosses found inside of the Trial of Chaos:
** Overall lowered the damage dealt by Bahlak, The Sky Seer
** Overall increased the damage dealt by Uxmal, the Beastlord
* All Quadrilla monster variants have been working out and now deal more damage.
* Reduced the damage of the 'Vornas, the Fell Flame' and 'Morvak, the Infernal' bosses.
* {{sl|Phantasmal Arrow}} no longer targets the ground. This fixes various range bugs it had with additional projectiles and Barrage.
* Spectral Fire now uses the player's stats for calculating its area of effect and dealing damage.
* Updated the Spectral Fire keyword to correctly state that damage modifiers do not scale the explosion further, this is purely a description change.
* Socketing an augment now shows distinct art representing the augment in that socket, rather than a generic rune image.
* Added an info popup when hovering the button to run Logbooks to make it clear you must first select a destination area.
* Updated the weapon requirement for the Smith of Kitava's {{sl|Temper Weapon}} skill to explicitly state that it cannot be used with Talismans.
* Updated the Slow keyword to state monsters cannot be slowed below 25% of their base speed.
* Further improved texture streaming to help prevent the unloading of active textures.

### Bug Fixes
* Fixed an issue where The Immured Fury wouldn't spawn.
* Fixed a bug where skills that could cancel other skills would try walk into range when clicking far away using click to move. This also fixes a case where Dodge Roll could be used to cancel a skill then cancelled again after, as now the Dodge Roll happens immediately.
* Fixed the {{sl|Fury of the Mountain}} Skill being capable of being used without Mana.
* Fixed a bug where Amanamu's Gaze and Queen of the Forest were preventing the movement speed modifier from sprinting, unless you had both of them.
* Fixed a bug where players could travel to child instances via waypoints.
* Fixed Abyss Atlas Passive Skills that applied to Depths Chance were not applying to Boss Depths Chance.
* Fixed a bug where {{sl|Devour}} could not consume your minions when {{sl|Sacrifice}} was active.
* Fixed some cases where you could get stuck on objects when using {{sl|Rend}} and {{sl|Devour}}.
* Fixed a visual bug where Spectral Fire's visual explosion was half its intended size.
* Fixed a bug where {{sl|Raging Spirits}} couldn't be targeted by Skeletal Arsonist's Explosive Demise command skill
* Fixed a bug where Fate of the Vaal encounters in Spires of Deshar, Matlan Waterways and Solitary Confinement didn't have a guaranteed reward.
* Fixed a bug where Abyssal Eyes were not included in Socketed Item counts, notably on Morior Invictus.
* Fixed a bug where certain cosmetic shapeshift ability effects weren't displaying (e.g. the fiery bear paws of {{sl|Walking Calamity}}).
* Fixed a bug where bosses spawned from the Fate of the Vaal encounters would prevent the Holten Estate or Derelict Mansion bosses from functioning.
* Fixed a bug where the atlas passive nodes for increasing the chance of spawning monsters loyal to Amanamu and Ulaman boosted the other faction.
* Fixed an issue where the Headhunter Unique was sharing visual effects from The Flesh Poppet Unique.
* Fixed several conversation topics that had empty dialogue for Druids.
* Fixed a bug where the Abyssal Tornado Effect Microtransaction would remain visible forever if it has absorbed shocked ground.
* Fixed the {{sl|Lunar Blessing}} howl moon beam effect being spawned twice
* Fixed a bug where the Unique Jewel Prism of Belief could not roll modifiers for {{sl|Living Bomb}}.
* Fixed Uhtred supports counting Meta gems as Support Gems when determining whether their effect applies or not.
* Fixed a bug where the Kulemak's Desecration mod would not work around certain monsters when stolen by the player.
* Fixed a bug that prevented Orb of Chance being used on Life and Mana Flasks that had a non-boss drop Unique Flask on their base type.
* Fixed an issue where the Trial of the Sekhemas Map Pin wasn't highlighted correctly in the World Map while you were on the Ascent to Power quest.
* Fixed a bug where {{sl|Walking Calamity}}'s meteors displayed attack speed scaling in the skill popout window.
* Fixed a bug where {{sl|Rampage}}'s displayed damage in the skill popout window scaled with attack speed.
* Fixed a bug where textures would appear blurred on the Xbox Series X.
* Fixed a bug where the Phoenix Dodge Roll effect was invisible on PS5.
* Fixed a common client crash on Xbox.
* Fixed a crash when using {{sl|Firestorm}}.
* Fixed a crash when unsocketing Garukhan's Resolve from a Crossbow ammo skill.
* Fixed a crash when using {{psl|Hollow Palm Technique}}.
{{Blockquote bottom}}

## Hotfixes
The following hotfixes were deployed after the 0.4.0d patch.

### Restart Fix
These are the patch notes for restart fix.

{{Blockquote top}}
* Fixed a bug introduced in 0.4.0d which could prevent you returning to your old Vaal Ruins instance, causing your temple to destabilise.
{{Blockquote bottom}}

### Hotfix 1
These are the patch notes for hotfix 1.

{{Blockquote top}}
* Fixed a client crash where Disciple of Varashta minions would crash their party members.
* Fixed a bug where Disciple of Varashta minions could be stuck off-screen.

This patch has been deployed without restarting the servers. You will need to restart your client in order to receive the client changes in this patch.
{{Blockquote bottom}}

### Hotfix 2
These are the patch notes for hotfix 2.

{{Blockquote top}}
* Temple Crystals and Medallion maximums are now shared between other characters on your account. Players will need to log into their characters to share their highest maximum.
{{Blockquote bottom}}

### Hotfix 3
These are the patch notes for hotfix 3.

{{Blockquote top}}
* Updated the descriptions for Temple Room Cards to more accurately describe what the Room rewards as well as which Medallions can be found in a given Room.
* Fixed a bug where hovering ground item labels would not always highlight them immediately under certain conditions.
* Fixed a bug where Abyss Omens would attempt to be placed into the Ritual Stash when you have the Ritual Stash Affinity set but not the Abyss Stash affinity.
* Fixed a bug where you would get stuck when exiting a row boat in the Beacon of Salvation guild hideout.

This patch has been deployed without restarting the servers. You will need to restart your client in order to receive the client changes in this patch.
{{Blockquote bottom}}

## References
{{Reflist|refs=

}}
