# Weapon set
source: https://www.poe2wiki.net/wiki/Weapon_set
last_edit: 2026-12-14T00:21:27Z
categories: Game mechanics

{{Keyword infobox|WeaponSets}}
Weapon sets allow for equipping different main hand and off hand equipments that can be swapped between during gameplay. Players can also assign a certain amount of passive skill points to weapon sets individually.

__TOC__

## Mechanics
Characters can equip two sets of weapons or off hands. Each of your skills can be assigned one or all specific weapon sets as long as they are compatible with the equipped items; if a skill is assigned to only be used on specific weapon sets, the weapon set is swapped automatically when using that skill. Certain skills such as Blink must be assigned to all weapon slots to be usable.

It is also possible to switch between them manually through a keybind for weapon swapping or in the inventory panel. The default weapon swap keybind is {{key press|X}}.

You can set an equipment to be used in all weapon slots by right-clicking the weapon set button from the Equipment menu.

The Master-at-Arms notable Manifold Master grants a third weapon set. 

### Modifiers behavior
When swapping weapon sets, character stats are recalculated immediately using the active set.

* Life, Energy Shield, and Runic Ward: If the current value exceeds the new maximum, it is immediately set to the new maximum. If it is below the new maximum, the current value is not modified.
* Mana: If the current value exceeds the new maximum, it rapidly decay down to the new maximum. If it is below the new maximum, the current value is not modified.
* Spirit: Recalculated instantly when swapping weapon sets, disabling/enabling skill accordingly
* Other character modifiers: Recalculated instantly when swapping weapon sets.
* Skills modifiers: Modifiers (damage, duration, cooldown, etc.) are snapshotted when the skill is used.

For example, if you:
* support Mana Tempest with Arcane Surge support
* cast Mana Tempest only from weapon set 2, but otherwise use weapon set 1 all the time
* have 50% increased skill effect duration on weapon set 2 but not on weapon set 1 (from weapons or passive skills)

If you gain Arcane Surge from Mana Tempest, it will last 15 seconds (10s base + 50%) even if you currently have weapon set 1 equipped, because Mana Tempest was cast with weapon set 2.

## Weapon set passive skill points
{{Keyword infobox|WeaponSetPassiveSkillPoints}}
Players can assign passive skills for a specific weapon set by using Weapon Set Passive Skill Points to flexibly allocate different passive skills for different skills. Weapon set passives require an equivalent number of unallocated regular passive skill points to allocate. They do not inherently grant extra passive skill points. Instead, they convert a number of your passive skill points into weapon set passive skill points. Keystone passive skills and jewel sockets cannot be assigned to separate weapon sets.

These can be obtained from certain bosses or quests in the acts which reward a Book of Specialisation, or certain bonus objectives. A total of 24 points can be earned across the campaign:

;Act 1
* Defeat The Crowbell
* Complete {{ql|The Lost Lute}}
;Act 2
* Defeat Kabala, Constrictor Queen
* Complete {{ql|Tradition's Toll}}
;Act 3
* Defeat Mighty Silverfist
* Perform the Blood Sacrifice in Aggorat with the Sacrificial Heart
;Act 4
* Complete {{ql|Dark Mists}} (Mist-shrouded Tome)
* Speak to Hinekora in the Trial of the Ancestors (Tattoo of Hinekora)
;Act 5
* Defeat Thrax, Cyclops of Trarthus and give Veronica to Cedrus
* Defeat Armando, the Showman
;Act 6
* Defeat Oriana, the Fractured
* Defeat The Beast then speak to Doryani in Endgame

These points can be distributed as follows:

* Set 1: Up to a maximum of 24 points.
* Set 2: Up to a maximum of 24 points.

One additional Weapon Set passive point can be acquired from Olroth's Boon, which can be obtained as a reward from an extremely rare 10-rune Verisium Remnant.

The Master-at-Arms notable Manifold Master converts 6 regular passive points into weapon set passive points, and the Witchhunter notable Weapon Master converts 100 regular passive points into weapon set passive points.

The same number of weapon set passive skill points must be unspecced in order to reallocate them as a regular passive skill point.

## Version history
{{Version history table header}}
{{Version history table row|0.5.5|
* Fixed a bug which would allow Skills from an alternate Weapon Set to be used without the corresponding Weapon swap occurring.
* Fixed a bug which would allow Auras and Support Gems from an inactive Weapon Set to still apply to the player.
* Fixed a bug which would allow using a Unique item granted Skill with non-Unique Weapons which were equipped in another Weapon Set.
}}
{{Version history table row|0.3.0|
* Swapping weapons is now instant.
* Added the option to assign your equipped weapon(s) to both of your weapon sets instead of needing to use different items in each weapon set. This can be enabled by right clicking the weapon set icon on keyboard and mouse, or holding Y/triangle with the weapon highlighted on controller.
* Shapeshift no longer has its own weapon set.{{Undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki=Weapon swap}}
