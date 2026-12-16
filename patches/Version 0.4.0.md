# Version 0.4.0
source: https://www.poe2wiki.net/wiki/Version_0.4.0
last_edit: 2025-12-16T01:39:32Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Pages with broken item links, Pages with broken skill links, Versions

{{version
| before                 = 0.3.1f
| patch                  = 0.4.0
| patchdate              = December 12, 2025
| after                  = 0.4.0b
}}

## Patch notes
These are the official patch notes for Path of Exile 2 version 0.4.0 released by Grinding Gear Games.

{{Blockquote top}}
### The Fate of the Vaal League
Start fresh in a new economy with The Fate of the Vaal league. All of your old characters from Early Access are still present in the Early Access leagues but a free passive tree refund has been granted due to the changes. We would highly encourage you to join the new leagues to fully take in the changes we've made with the 0.4.0 update.

* In the Fate of the Vaal league you will find remnants of the ancient Vaal civilisation scattered throughout Wraeclast.
* Now that corruption has returned to the land, the long-dead Vaal structures throughout Wraeclast are activating and affecting nearby creatures. Sacrifice the afflicted monsters to power the devices, and travel to Lira Vaal, the ancient temple of Atziri. Gather enough power to modify the Temple and create your desired layout. Each room in the Temple offers great rewards, from stashes of currency and equipment to something more interesting. Placing rooms next to other rooms that benefit them will level them up, adding new challenges and rewards to find. Complete more beacons to get more energy to fuel more additions to the temple. Explore the Queen of the Vaal's opulent temple during the height of her power in the capital of the ancient empire. With the power of the Beast, Atziri plans to risk her entire civilization in pursuit of eternal youth. Can she be stopped? Her Royal Architect and devoted followers will work against you, but perhaps the past is not set in stone…
* There are Standard, Hardcore and Solo Self-Found variations of The Fate of the Vaal League available. They have the same core mechanics and items, and you can create private league versions of these leagues.

### New Content and Features
* Added a new playable character class, the Druid.
* Added the new Oracle and Shaman Ascendancy Classes for the Druid.
* Added over 20 new Skills, primarily Primal Skills.
* Added over 35 new Supports.
* Also introduced over 8 new Lineage Supports, much more powerful Supports that are only available in Endgame.
* Added over 250 new passive skills to the passive tree.
* Added over 10 new Unique Items.
* Added a new weapon class: Talismans. Talismans are two-handed martial weapons that are used for shapeshifting attacks. Equipping a talisman shapeshifts you into an animal form and grants you a basic attack skill for that form. You can swap your chosen form at any time.
* Added 4 new Augment items with new modifiers that you can craft onto your items.
* Continued to incrementally improve the sound, art, effects and environments.

### Abyss as a Core Mechanic
* Abyss has been added to the core game. You can find Abyss encounters in specific campaign areas, starting in Act 2. Abyss encounters have been added to the Endgame, as well as Abyss Tablets and related modifiers.
* Added an Atlas Passive Tree for the Rise of the Abyssal Content.
* Preserved Vertebrae no longer drop.
* Updated The Well of Souls quest to account for the fact that Abysses no longer spawn in all campaign areas.

### General Improvements
Significant optimizations to CPU performance have been made. These changes both improve the speed of key operations, and allow us to utilise more of your CPU cores, resulting in higher frame rates. Overall, you should get at least a 25% boost, and significantly less frame spikes when CPU bound. This is especially impactful for heavy gameplay situations. Note that if you are GPU bound, you will not see any improvement from these changes. When GPU bound, lowering render resolution or using Dynamic Resolution will improve performance.

### Player Changes
* Tailwind now grants 1% increased movement speed, 2% increased Skill Speed (previously 3%), 10% increased Evasion Rating (previously 15%) and prevent 1% of Damage from Deflected Hits per stack.
* Base unarmed attack time is now 1.65 attacks per second (previously 1.4).
* Modifiers to the number of enemies required to be considered Surrounded can no longer reduce the required number of enemies below 1.
* Rage regeneration now pauses rage decay similarly to other means of gaining rage. This means that your rage will never decay while it is regenerating.
* All rage spending costs have been changed to 10 rage. Rage no longer causes a visual effect on your character until you have 10 or more Rage so that you know that you can use these abilities.
* You now lose 5 rage per second if you have not taken damage or gained rage in the past 4 seconds (from 10 rage per second if not taken damage or gained rage in the past 2 seconds).
* Physical Damage Reduction from Armour can no longer cause a hit to deal 0 damage. This is mostly targeted at preventing cases where multi-hitting player skills could deal 0 damage to armoured monsters at very low levels. In these cases, the hit will now deal 1 damage.
* Igniting aura effects, including Ignited Ground, no longer apply infinite ignites. Instead they apply regular ignites with standard duration, and will reapply them after they expire the next time the aura applies flammability to that target (the same as if Ignite had been removed from the target).
* When Parrying, you now hit all enemies in an area in front of you, in addition to the enemy who instigated the Parry.
* Parry now always hits the enemy you parried, regardless of distance.
* Sprinting no longer prevents heavy stun buildup decay.
* Totem Placement speed now also scales the speed at which Totems emerge.

### Ascendancy Changes
All Skills granted by an Ascendency are now automatically activated when granted (some previously required the player to manually activate them).

#### Deadeye
* Wind Ward has been Removed.
* Bullseye now requires Called Shots. Bullseye now applies 10 Critical Weakness (previously 5).
* Added a new Mirage Deadeye Ascendancy Passive Skill which grants the {{sl|Mirage Deadeye}} Meta Skill. Mirage Deadeye: While active, firing a Ranged Attack Projectile will create a Mirage that uses socketed Ranged Attacks for a short duration, then vanishes. You cannot create another Mirage for a short time after initially creating one.

#### Pathfinder
* Contagious Contamination has been Removed.
* Practical Remedies has been Removed.
* Running Assault now also grants Cannot be Heavy Stunned while Sprinting.
* Added a new Path Seeker multi-choice Ascendancy Passive Skill with the following choices: Path of the Warrior - Can Allocate Passives from the Warrior's starting point, Path of the Sorceress - Can Allocate Passives from the Sorceress's starting point. Each choice also Grants 4 Passive Skill Points.
* Traveller's Wisdom now requires Path Seeker. Traveller's Wisdom now instead grants Attribute Passive Skills offer additional Options:
** 5% increased Damage
** 5% increased Global Defences
** 5% increased Cost Efficiency

#### Amazon
* Elemental Surge reworked:
** Grants Skill: {{sl|Elemental Surge}}
** Now provides When you consume a Charge Trigger Elemental Surge to gain 3 Lightning Surges.
* Surging Avatar reworked:
** Now provides When you consume a Charge, Trigger Elemental Surge to instead gain 2 Cold, Lightning and Fire Surges.

#### Ritualist
* Ritual Sacrifice Stolen Modifier duration is 82-120 seconds from Gem level 1-20 (previously 15-19.75). Quality is now +20 seconds to Stolen Modifier duration (previously +2).
* Corrupted Lifeforce now also has You deal 15% more Damage to Enemies Affected by {{sl|Blood Boil}}.

#### Warbringer
* Imploding Impacts now also grants Fully Broken Armour you inflict increases all Damage Taken from Hits instead.
* The Ancestral Warhorn minion summoned by Warbringer's Answered Call notable now more consistently hits close-up enemies with the second part of its slam attack.

#### Titan
* Surprising Strength has been removed.
* Crushing Impacts now also Grants 25% more Damage against Heavy Stunned Enemies.
* Added a new Mountain Splitter Ascendancy Passive Skill which grants Every Third Slam Skill that doesn't create Fissures which you use yourself causes 3 additional Aftershocks ahead and to each side of the initial area. Requires Crushing Impacts.

#### Smith of Kitava
* Each Notable connected to the Smith's Masterwork Notable now grants +200 to Armour in addition to its other bonuses.
* Padded Plates has been removed.
* Lead Lining has been removed.
* Heavy Bracing has been removed.
* Added Kitavan Imprint in place of Padded Plates, which causes your Body Armour to grant 60% increased Glory Generation.
* Added Spiked Plates in place of Lead Lining, which causes your Body Armour to grant 100% increased Thorns Damage.
* Added Tribute to Utula in place of Heavy Bracing, which causes your Body Armour to grant 30% increased Spirit.
* Internal Layer now reduces Critical Damage taken by 100% (previously 50%).
* Heatproofing now causes your Body Armour to grant the bonus of being Unaffected by all Damaging Ailments (previously just ignite).
* The {{sl|Fire Spell on Melee Hit}} Skill granted by Heat of the Forge on Smith of Kitava now costs no mana when triggering Socketed Spells. It also now gains 10% increased Damage per Level, up to 200% increased Damage at gem level 20.
* The {{sl|Temper Weapon}} Skill granted by Against the Anvil on Smith of Kitava now costs no mana. The Combust triggered by it's Empowered Attacks now deal 25% more Damage at all Levels and has a base radius of 3 Metres (previously 2.5 metres).
* The {{sl|Manifest Weapon}} Skill granted by Living Weapon on Smith of Kitava now changes target less frequently, and thus spends more time actively attacking. Additionally:
** As a Mace, now has a cooldown of 6 seconds (from 10 seconds) for its Slam Skill.
** As a Quarterstaff, now has a cooldown of 6 seconds (from 10 seconds) on its Sweep Skill.
** As a Spear, fixed a bug where the damage dealt while it was Dashing towards enemies didn't cover the full distance of the Dash.

#### Infernalist
* Seething Body no longer grants While on High Infernal Flame, you and Allies in your Presence Gain 50% of Damage as Fire Damage. Seething Body now grants Gain Elemental Archon when you cast a Spell while on High Infernal Flame. Elemental Archon does not expire while on High Infernal Flame. Lose Elemental Archon on reaching maximum Infernal Flame.

#### Blood Mage
* Whispers of the Flesh now also grants Targets Cursed by you have 100% reduced Life Regeneration Rate.

#### Stormweaver
* Refracted Infusion now grants: When collecting an Elemental Infusion, gain another different Elemental Infusion (previously 50% chance).
* Storm's Recollection now also grants Remnants can be collected from 50% further away.
* Multiplying Squalls now grants +2 to Limit of Elemental Skills (previously 1).

#### Chronomancer
* {{sl|Inevitable Agony}} granted by Inevitability has been updated:
** Now ignores the Curse Limit.
** Now causes Cursed Targets to take 50% of Hit Damage dealt to them while Cursed again when Curse expires (previously 20% at Gem level 1, scaling to 33% by Gem level 20).

#### Gemling Legionnaire
* Thaumaturgical Infusion now grants: +1% to Maximum Cold Resistance per 3 Blue Support Gems Socketed (previously 4). +1% to Maximum Fire Resistance per 3 Red Support Gems Socketed (previously 4). +1% to Maximum Lightning Resistance per 3 Green Support Gems Socketed (previously 4).
* Thaumaturgical Dynamism granted by Advanced Thaumaturgy Notable Passive Skill now generates a Charge once every five seconds (previously once every eight seconds).

#### Tactician
* The {{sl|Supporting Fire}} Skill granted by Unleash Hell! Notable Passive Skill has been updated: Command: Death From Above Cooldown is now 20 seconds (previously 40). Now fires a Volley every 0.75 seconds (previously every 2 seconds). Now fires 6 total Volleys (previously 4). Now has 14 metre width (previously 7.5 metre width). Attack Damage is now 763% (previously 1140%).
* Strategic Embankments Notable Passive Skill has been updated:
** Artillery Ballista no longer grants 40% increased Immobilisation Buildup, now grants 20% increased Skill Speed.
** Siege Ballista no longer grants 50% increased Damage against Immobilised Enemies, now grants 25% more Damage against Immobilised Enemies.
** Mortar Cannon now grants 25% of Damage Gained as extra Fire, from 15%.
** Added Spell Totem to Embankment Auras.
** Spell Totem grants 50% increased Critical Hit Chance.

#### Witchhunter
* Witchbane now has Enemies have Maximum Concentration equal to 30% of their Maximum Life (previously 40%). This is a buff.
* Ceremonial Ablution now instead grants {{sl|Sorcery Ward}} also protects against Physical and Chaos Damage.

#### Invoker
* ...and Protect me from harm: Now grants 35% less Evasion Rating (previously 50% less).
* The Soul Springs Eternal now additionally grants Meta Skills have 50% increased Spirit Reservation Efficiency.
* {{sl|Unbound Avatar}} Skill granted by ...and I Shall Rage has been updated:
** Now has a cooldown of 12 seconds.
** Gain Unbound Fury when you inflict an Elemental Ailment with a Hit on an Enemy, no longer has 'No more than once every 0.2 seconds for each type of Ailment'.
** Shocking and Igniting now grant 1 Unbound Fury (previously 2).

#### Acolyte of Chayula
* Embrace the Darkness now gives +10 to maximum Darkness per Level (previously +8).
* The {{sl|Into the Breach}} Skill granted by Waking Dream' Red Flames now Leech 15% Life (previously 7%).
* The Into the Breach Skill granted by Waking Dream' Blue Flames now Leech 15% Mana (previously 7%).
* The Into the Breach Skill granted by Waking Dream' Purple Flames now last 8 seconds (previously 5 seconds).
* The Into the Breach Skill granted by Waking Dream' Flames are now created closer to the Player.
* Choice of Power, Choice of Life and Choice of Mana now all also grant 50% increased effect of Remnants, and 50% increased Remnant Pickup Range.
* The {{sl|Void Illusion}} Skill granted by Grasp of the Void now has a Cooldown of 4 seconds at all gem levels (previously 6-4).
* The Void Illusion Skill granted by Grasp of the Void now deals 350-1268% Attack Damage at Gem levels 1-20 (previously 185-670%).
* The Void Illusion Skill granted by Grasp of the Void now has 3 Cooldown Charges (previously 1).

### Passive Skill Tree Changes
With the addition of the Druid and other new game mechanics we've added passive support for these throughout the Passive Skill Tree. There are many new clusters, mostly in the Druid area of the tree, and many existing Passive Skills have been updated. These changes may result in your existing passive tree being forcefully refunded if you had allocated nodes around the areas where the layout changed.

* Added more than 250 new Passive Skills to the Druid side of the passive tree.
* The values of Flammability Magnitude on the Passive Tree have been increased massively.
* All instances of gaining Flame, Ice and Lightning Archon have been changed to gain Elemental Archon, to better support builds using multiple Elements. Archon related passives on the tree have been adjusted accordingly and condensed.
* The Hollow Palm Technique Keystone now Grants 1% more Attack Speed per 75 Item Evasion Rating on Equipped Armour Items (previously 25). Base unarmed attack time is now 1.65 attacks per second (previously 1.4).
* The Walker of the Wilds Keystone has been removed from the passive tree and its effects have been moved onto a newly added Lineage Support.
* The Elemental Equilibrium Keystone now grants Cold Infusion Remnants you create are instead Fire, Fire Infusion Remnants you create are instead Lightning, Lightning Infusion Remnants you create are instead Cold.
* The Crimson Assault Keystone Passive Skill now also grants 50% more Magnitude of Bleeding you inflict.
* Passives that granted reduced Movement Speed Penalty from using Skills while moving on the Passive Tree have had their values lowered. More passives on the tree now grant the stat to make up for some of this.
* Added 3 new Attack Area of Effect Clusters to the Monk part of the Passive Tree.
* Added two projectile speed clusters to the Passive Tree in the Mercenary section.
* Added a new bow cluster and modified a projectile cluster in the ranger section of the tree, granting Surpassing chance to fire an additional Arrow.
* Added a new cluster between Witch and Monk called Remnant Attraction.
* Principal Infusion now has Remnants can be collected from 30% further away (previously 20%).
* The Grand Tribute notable from the Undying Hate{{sic}} Unique Jewel now has Remnants can be collected from 80% further away if you have at least 100 Tribute (previously 50%).
* Small nodes on the passive tree that grant Remnant Pickup Range now grant Remnants can be collected from 20% further away (previously 15%).
* Small nodes on Ascendancies that grant Remnant Pickup Range now grant Remnants can be collected from 25% further away (previously 20%).
* The small passive connected to the Invigorating Grandeur and Everlasting Glory notables now grants 20% increased Presence Area of Effect instead of Skills a chance to not consume Glory.
* The Pure Power notable no longer grants 2% increased Lightning Damage per 10 Intelligence. Instead it now grants 10% more Maximum Lightning Damage.
* Wild Storm no longer grants 15% more Maximum Lightning Damage. It instead now grants: Gain 4% of Damage as Extra Lightning Damage, Gain 4% of Damage as Extra Cold Damage and +10 to Dexterity.
* Renamed Tandem Assault passive tree node to Hunting Companion, with no change to functionality.
* Changed the stats on several small passive tree nodes around the Inspiring Ally, Hunting Companion, Sic 'Em, and Nourishing Ally nodes. Companion cluster small passive skills now generally no longer grant both Companions deal increased Damage and increased Damage while your Companion is in your Presence.
* Added some additional Parry-related passive nodes to the tree.
* Made changes to some existing Parry-related passive nodes, including additional Parry Debuff Magnitude.
* Falcon Dive now grants 1% Attack Speed per 400 Accuracy Rating, up to 20%. The node now grants 4% increased attack speed as well.
* Added two clusters with increased ailment chance to the Ranger and Monk sections of the tree.
* Curse Area passive skills on the Passive Tree have been halved, now granting 10% Curse Area of Effect (previously 20%). The Zone of Control Notable skill now grants 20% increased Curse Area of Effect (previously 40%) but also grants 10% increased Curse Magnitudes (previously 8%). The Curse Area small passives on the Lich and Abyssal Lich now grant 15% increased Curse Area (previously 25%).

### Gem Changes
#### Support Changes
* Crescendo I, Crescendo II, and Crescendo III are now Intelligence Support gems (previously Dexterity).
* Perpetual Charge is now an Intelligence Support gem (previously Dexterity).
* Mark for Death I is now a Strength Support gem (previously Dexterity).
* Gambleshot is now an Intelligence Support gem (previously Dexterity).
* Brambleslam is now a Strength Support gem (previously Dexterity).
* Disabled the Font of Rage Support Gem.
* Disabled the Ricochet III Support Gem.
* Disabled the Greatwood II support.
* Greatwood I is now a Lineage support, Cirel's Cultivation.
* Ambrosia I is now a Tier II support (previously Tier III).
* Added Ambrosia II as a Tier-III support, which consumes 35% of your Mana Flask's maximum charges, granting 1% of damage as extra Lightning damage per charge consumed.
* Ambrosia support is now Ambrosia I and consumes 14% of your Mana Flask's maximum charges, granting 2% of damage as extra Lightning damage per charge consumed (previously consumed 20% and granted 3% per charge consumed).
* Magnified Area II support gem no longer causes the supported Skill to deal less damage.
* The Inevitable Critical Support has been renamed to Inexorable Critical I Support.
* Added the missing Chaos tag to extraction support.
* Second Wind I can no longer support Meta skills.
* Second Wind II can no longer support Meta skills.
* Second Wind III now has Restore 1% of maximum Life on use per one second cooldown of Supported Skills (previously 2%). Can no longer support Meta skills.
* World-Drop Lineage Supports are now less common overall. Specific Lineage supports have been adjusted relative to others.
* Atalui's Bloodletting Lineage Support now grants 2% extra Physical damage per 20 Life cost (previously per 10 life cost), up to 40%, and no longer has a cost multiplier.
* Xoph's Pyre now grants Supported Skills gain 40% of Fire Damage as Extra Chaos Damage (previously 20%).
* Esh's Radiance now grants Supported Skills gain 40% of Lightning Damage as Extra Chaos Damage (previously 20%).
* Tul's Stillness now grants Supported Skills gain 40% of Cold Damage as Extra Chaos Damage (previously 20%).
* Uul-Netol's Embrace now grants Supported Skills gain 40% of Physical Damage as Extra Chaos Damage (previously 20%).
* Einhar's Beastrite now grants Killing Blows from Supported Strike Skills Against Rare Monsters grant two of their Modifiers for 5 Minutes (previously 40 seconds).
* Zarokh's Refrain now grants Supported Spells Echo 3 Times (previously 2) and now grants Echoes From Supported Spells have 40% Increased Area of Effect.
* Uruk's Smelting now grants Fully Breaking Armour with Supported Skills causes affected targets to Permanently take 5% increased Physical Damage, up to 20% (previously 2% up to 20%).
* Vilenta's Propulsion now grants 75% of Increases and Reductions To Cast Speed Also Apply to Projectile Speed for Supported Skills (previously 50%).
* Ahn's Citadel now no longer has Supported Skills have 30% less Area of Effect or Supported Skills Deal 30% less damage with hits.
* Tecrod's Revenge now Grants Minions from Supported Skills Die 20 seconds after their Life is reduced To 0 (previously 10 seconds) and Minions from Supported Skills Gain 40% Increased Attack and Cast Speed when their Life is reduced to 0 (previously 20%).
* Rigwald's Ferocity now has Supported Skills have 30% increased Attack Speed if used in Weapon Set I (previously 20% more Attack Speed).
* Ratha's Assault now Grants Supported Skills Load 5 Bolts When You Dodge (Previously 3) And Supported Skills Load 4 Additional Bolts (previously 3). Ratha's Assault now has Supported Skills have 20% Increased Attack Speed.
* Arjun's Medal now Grants a 100% Chance To Load A Bolt Into All Crossbow Skills On Dealing A Killing Blow With Supported Skill (previously 35%).
* Kaom's Madness now Grants Supported Skills Deal 20% less damage (previously 40%).
* Tawhoa's Tending now grants Totems created by Supported Skills have 25% More Life (previously 50%) and now Tawhoa's Vengeance's Explosion deals base Physical Damage equal to 20% of Totem's Maximum Life (previously 10%).
* Atziri's Allure now has Supported Skills have 20% Less Curse Effect (previously 25%).
* Garukhan's Resolve now Grants Maximum Critical Hit Chance with Supported Skills is 50%, Also no longer Grants Supported Skills becomes usable after you have moved 20 Metres - Supported Skills become unusable again after use.
* Kurgal's Leash now Grants Gain Unholy Might for 15 Seconds on Commanding Minions from Supported Skills (previously 5 seconds) And now also grants Minions from Supported Skills gain Unholy Might for 15 Seconds when Commanded (previously 5 seconds).
* Arakaali's Lust now Grants Supported Skills deal 8% More Damage With Hits for each Poison on the Enemy, up to 40% (previously 6% more up to 30%).
* Tacati's Ire now has Poisons from Supported Skills deal damage 2% Faster Per Rage (previously 1%).
* Ailith's Chimes now grants 25% Chance to Gain a Power Charge when expending Combo with Supported Skills Per Combo Expended This Chance Can Exceed 100% (previously 10% Chance).
* Arbiter's Ignition now has 100% chance to gain Elemental Archon on Igniting an Enemy with Supported Skills (previously 20% chance to gain Flame Archon).
* Nova Projectiles I no longer causes Supported skills to gain 4 Additional Projectiles or Supported Skills now deal 40% less Damage.
* Added Nova Projectiles II, causing Supported skills to gain 6 Additional Projectiles, deal 50% less Damage and applying a Cooldown Time of 8 seconds to Supported Skills.
* Piety's Mercy renamed to Dominus' Grasp.
* Dominus' Grasp now instead grants Supported Skills Chain 100% more times.
* Chain I Support no longer grants Supported Skills Chain 100% more times. Now grants Supported Skills deal 30% less Damage with Hits (previously 50%).
* Chain II Support no longer grants Supported Skills Chain 100% more times. Now grants Supported Skills Chain +2 Times (previously +1). Now grants Supported Skills deal 50% less Damage with Hits (previously 40%).
* Chain III Support no longer grants Supported Skills Chain 200% more times. Now grants Supported Skills Chain +2 Times.
* Culmination I Support more damage per Combo now has a cap of 10 Combo.
* Culmination II Support more damage per Combo now has a cap of 20 Combo. Now grants Supported Skills deal 2% more Damage per Combo (previously 3%).
* Stormfire Support: Now causes enemies Shocked by Supported Skills to take a percentage of Ignite damage as Lightning damage as well as Fire damage. (previously Shocks from Supported Skills do not expire on Ignited enemies).
* Living Lightning's living lightnings' Attacks now deal the same amount of damage for each Hit in the Chain (previously erroneously dealing less damage per subsequent Hit in the Chain).
* Living Lightning II now has a Cooldown count of 8 (previously 5).
* Enraged Warcry and Rageforged Supports are now treated as spending Rage.
* Upheaval and Branching Fissure Supports are no longer restricted to melee attacks. They can now support any skill which creates fissures.
* Impact Shockwave support now actually makes aftershocks, allowing interaction with aftershock-specific area and damage modifiers. Previously it was actually a variant of Melee Splash, which did not benefit from those. This also allows a strike to cause both an Impact Shockwave aftershock, and melee splash, from the same hit.
* Impact Shockwave can now support non-strike Wind attacks.
* page=Spark (Earthbound) granted by the Earthbound Unique Voltaic staff is no longer mistakenly supportable by cooldown supports.
* Ancestral Cry is no longer mistakenly supportable by cooldown supports.
* Plague Burst, from Bursting Plague, is now supportable by cooldown supports.
* Ember Fusillade granted by Dusk Vigil Unique Ashen Staff is no longer mistakenly supportable by cooldown supports.
* Quill Burst is now supportable by cooldown supports.
* Armour Explosion is now supportable by cooldown supports.
* Volcanic Eruption is now supportable by cooldown supports.
* Brambles, from Brambleslam, is now supportable by cooldown supports.

#### Skill Changes
* The Frozen Mandibles monster can once again no longer be bound as a Spectre or Tamed Beast.
* Buffed Bind Spectre variants of certain monsters in each Act and their Endgame variants. Further details on which monsters have been adjusted will be posted separately prior to release.
* Palm Skill movement has been adjusted to reduce cases in which the player successfully uses the Skill but fails to Hit the enemy after dashing.
* Ice Fragments (created by skills such as from Escape Shot and Ice-Tipped Arrows) are now only able to hit each enemy once per group of Fragments created.
* The per-target hit limits on Firestorm, Icestorm, Rain of Arrows and Hailstorm Rounds are now displayed.
* Whirlwinds now take on elements from overlapping allied Elemental Ground for 8 seconds (previously 4).
* Added Wind type to the following Skills: Twister, Whirling Slash, Wind Blast, Wing Blast, Whirlwind Lance, Wind Serpent's Fury, Tornado, Tornado Shot, the Projectiles created by Staggering Palm
* Fixed the following skills having modifiable Limits that were not described as Limits: Frozen Locus, Earthquake, Earthshatter, Shield Wall. These skills can also now be supported by Overabundance.
* Acidic Concoction can no longer Consume Poison nor trigger Acidic Burst from inanimate objects (like Vine Arrow plant).
* Invocation skills now have 0.2 second cooldowns.
* Temporal Chains, Elemental Weakness, Enfeeble, Vulnerability, Despair and Inevitable Agony now have lowered radius scaling for Gem Level 20+, increasing by 0.1 metres every 3 levels (previously every level).
* These changes are accompanied by a rework to Doedre's Undoing by changing it from scaling off Intellgence to instead scale based on the Supported Curses Level. This opens up the build without having to be Intelligence stacking.
* Freezing Salvo is now offered as a Tier III Skill Gem.
* Wind Blast is now offered as a Tier III Skill Gem.
* Attrition is now offered as a Tier IV Spirit Gem.
* Vaulting Impact is now offered as a Tier V Skill Gem.
* Ice-Tipped Arrows is now offered as a Tier V Skill Gem.
* Ancestral Cry: Volcanic Eruption now deals 165-211% of Attack Damage (previously 82-105%) at Gem levels 13-20. Now triggers Volcanic Steps every 1.2 metres travelled (previously on footstep).
* Ancestral Warrior Totem: No longer has 25% less Totem Attack Speed.
* Arc: Now has 50% increased Magnitude of Shock inflicted, instead of 50% more Magnitude of Shock inflicted.
* Arctic Armour: Now deals 8 to 12 Cold Damage per Stage at Gem level 4 (previously 16 to 24), scaling to 101 to 152 Cold Damage per Stage at Gem level 20 (previously 203 to 304). Now has 100% more Freeze Buildup. Now has 100% more Magnitude of Chill inflicted.
* Armour Breaker: Now deals 61-181% of Attack Damage (previously 60-156%) at Gem levels 3-20. Hits now break 11-4918 Armour (previously 11-4098) at Gem levels 3-20.
* Attrition: Now reserves 30 spirit (previously 60).
* Ball Lightning: Now deals 2 to 33 Lightning Damage at Gem level 11 (previously 1 to 19), scaling up to 6 to 105 Lightning Damage at Gem level 20 (previously 4 to 70). Now has 375% more chance to Shock (previously 750%). Fire-Infused Explosion now deals 166 to 249 Fire Damage at Gem level 11 (previously 90 to 135), scaling up to 570 to 856 Fire Damage at Gem level 20 (previously 287 to 431). Ignited Ground now ignites as though dealing 200 to 300 Fire Damage at Gem level 11 (previously 114 to 172), scaling to 744 to 1116 Fire Damage at Gem level 20 (previously 425 to 638).
* Barrier Invocation: Now reserves 30 spirit (previously 60).
* Cast on Minion Death: Now reserves 30 spirit (previously 60).
* Charge Regulation: No longer grants more Skill Speed while you have a Frenzy Charge. Now grants 24-25% increased Skill Speed while you have a Frenzy Charge at Gem levels 14-20.
* Comet: Fire-Infused Comet now deals 279 to 418 Fire and Cold Damage at Gem level 11 (previously 149 to 223), scaling to 1036 to 1554 Fire and Cold Damage at Gem level 20 (previously 553 to 829).
* Detonating Arrow: Now deals 99-192% of Attack Damage (previously 82-159%) at Gem levels 9-20.
* Disengage: Now grants two frenzy charges on Consuming the Parried Debuff at Gem level 8 up to three frenzy charges at Gem level 16.
* Elemental Conflux: Now has a Reservation of 60 spirit (previously 100).
* Elemental Invocation: Now has 25-68% increased Energy gained at Gem levels 8-20 (previously 12-57%).
* Electrocuting Arrow: Now has an Attack Speed of 110% of base (previously 80%). Now deals 114-250% of Attack Damage (previously 128-281%) at Gem levels 5-20. Projectile now converts 80% of Physical damage to Lightning damage (previously 50%).
* Escape Shot: Now fires 7 Ice Fragment Projectiles (previously 4), fires additional Ice Fragments as it levels up (11 at Level 20) and now deals 60-265% of Attack Damage (previously 55-172%). Ice Fragments now have an Explosion radius of 2 metres (previously 1.5 metres). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Explosive Spear: Now gains +1 limit of lodged Spears every 8 Gem levels. Frenzy-Charge-Empowered explosion now deals 200-724% of Attack Damage (previously 150-543%) at Gem levels 1-20. Now has 100% increased Ignite effect (previously 0%). Frenzy-Charge-Empowered explosion length now increases with level from 4-5.9 metres at Gem levels 1-20. Updated explosion visuals.
* Eye of Winter: Eye Projectile now travels a much longer distance. Eye Projectile now has 25% less base projectile speed. Cooldown is now 10 seconds (previously 15).
* Fangs of Frost: Now has 106-157% more Freeze Buildup (previously 68-107%) at Gem levels 3-20. Explosion now has 212-314% more Freeze Buildup (previously 304-428%) at Gem levels 3-20. Now has equal Magnitude of Chill inflicted as Freeze Buildup. Explosion Chilled Ground is now 8 seconds (previously 4).
* Firestorm: Now deals 31 to 47 Fire Damage at Gem level 11 (previously 16 to 23), scaling to 111 to 167 Fire Damage at Gem level 20 (previously 56 to 83). Storm radius is now 3 metres (previously 2.8. Now additionally has Fire Infusion grants 100% increased Damage. Fire Infusion now grants +1.5 metres to storm radius (previously 1.8). Fire Infusion now grants 100% increased bolt frequency (previously 200%). Cold infused Ice Bolts now deal 27 to 40 Cold Damage at Gem level 11 (previously 16 to 24), scaling to 95 to 143 Cold Damage at Gem level 20 (previously 58 to 86). Lightning Infused Lightning Bolts now deal 4 to 83 Lightning Damage at Gem level 11 (previously 2 to 44), scaling to 16 to 302 Lightning Damage at Gem level 20 (previously 8 to 156).
* Flameblast: Cooldown Time is now 10 seconds (previously 15).
* Fragmentation Rounds: Now has Bolts Pierce 2 targets at Gem level 1 scaling to Bolts Pierce 5 targets at Gem level 24 (previously 2 at all Gem levels). Base projectile speed has been increased by 50%.
* Freezing Mark: No longer causes an explosion. Instead, Freezing the marked target grants a Buff that grants damage extra as Cold damage for a duration, or until you mark another target.
* Frostbolt: Now has 120-195% more Magnitude of Chill inflicted at Gem levels 5-20. No longer has Chills Enemies as though dealing more damage.
* Frost Wall: Lightning-Infused Frostwall now deals 5 to 103 Lightning Damage at Gem level 9 (previously 4 to 68), scaling up to 23 to 444 Lightning Damage at Gem level 20 (previously 15 to 292). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Frozen Locus: No longer deals 80% less damage if destroyed within 0.5 seconds by something other than you. No Longer creates chilled ground. Ice Crystal no longer has collision. Now correctly works with increases to Limit. Frozen Locus Ice Crystals no longer have a hidden less damage taken from allies. Instead they now have a hidden more damage taken from monsters and the life of the Frozen Locus Ice Crystal has been greatly increased at later levels. This change has been made to make Frozen Locus stronger with things that scale off Ice Crystal life, while keeping the amount of damage to destroy the crystal from both players and monsters roughly the same. Frozen Locus Ice Crystal has 27-9536 maximum Life (from 430-1364).
* Gathering Storm: Perfect Timing window has been increased. Now has a much higher dash range. Shockwave now has Maximum 20 shockwaves per use (previously 8). Quality now grants Maximum +8 shockwaves per use (previously 2).
* Ghost Dance: Now has Maximum 3 Ghost Shrouds at all gem levels (previously 3-5 at gem levels 1-20). Duration between gaining Ghost Shrouds is now 7.6-6.1 seconds (previously 3.85-3.05) at Gem levels 4-20. Quality now instead provides 0-20% increased Reservation Efficiency.
* Glacial Cascade: Wave now Converts 80% of Physical damage to Cold damage (previously 60%). Final Burst now Converts 100% of Physical damage to Cold damage (previously 60%).
* Glacial Lance: Frenzy-Charge-Empowered explosion now deals 213-670% of Attack Damage (previously 274-598%) at Gem levels 7-20. Attack speed is now 60% of base (previously 50%). Now has 118-157% more Freeze Buildup (previously 68-107%) at Gem levels 7-20. Explosion now has 168-364% more Freeze Buildup (previously 116-214%) at Gem levels 7-20. Now has equal Magnitude of Chill inflicted as Freeze Buildup. Now Converts 80% of Physical damage to Cold damage (previously 60%).
* Hailstorm Rounds: Now stores 40-50 (previously 20-25) bolts at Gem level 11-20 . Now has an Attack Damage of 132-228% (previously 146-254%) at Gem levels 11-20. Now has 150% more reload speed (previously 100%). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Herald of Thunder: Now has an Attack Damage of 40%-122% (previously 47-143%) at Gem levels 4-20.
* Hexblast: Now has Maximum 10 Explosions per cast (previously 3).
* Ice Nova: Cold-Infused Ice Nova explosion and Chilled Ground radius are now 4.8 metres (previously 3.2). Cold-Infused Ice Nova now Deals 15 to 22 Cold Damage at Gem level 1-20 (previously 13-20), scaling to 448 to 672 Cold Damage at Gem level 20 (previously 394 to 591).
* Ice Shards: Skill description now correctly states it Cannot Chain and Projectiles target the ground. Shards now have 400% more damage 2 seconds after arming (previously 300% more damage 3 seconds after arming). Shard Explosion radius is now 2.5 metres (previously 1.4).
* Ice Shot: Now converts 80% of Physical damage to Cold damage (previously 70%). Cone Angle increased by approximately 50%. Now has 25% more Freeze buildup. Now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 173-296%). Quality now grants 0-30% more Magnitude of Chill inflicted (previously 0-20% more Attack Damage). Shards now has fires 9-11 Projectiles (previously 6-8). Shards now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 137-234%).
* Ice-Tipped Arrows: The Cooldown on Ice Fragments is now 150ms (from 300ms), Now Fires 5 Ice Fragments per Empowered Attack (from 3), and now deals 85-187% of Attack Damage (previously 64-131%). Now has a duration of 20 seconds (previously 8). Ice Fragments Explosion radius is now 1.8 metres (from 1.3). Empowered Attacks also gain 100% of Physical Damage converted to Cold Damage.
* Incendiary Shot: Now consumes 15 Heat to gain 100% more Ignite Magnitude (previously 30 Heat to gain 50% more Ignite Magnitude).
* Incinerate: Now additionally deals 11.1 Fire Damage per second at Gem level 1, scaling to 57.5 Fire Damage per second at Gem level 20. Ignited Ground duration is now 8 seconds (previously 4). Now has Ignites from a single use of this Skill Compound if not from Ignited Ground. Quality now grants 20% more Ignite duration (previously ignite magnitude). Now gains 7-2 milliseconds of fuel per Mana spent (previously 10-5). Now can store up to 5 seconds of fuel (previously 10 seconds). No longer has multiple maximum stages or deals 30% more damage per stage. No longer has 50% Less Ignite duration. No longer has Inflicts 80% less Flammability Magnitude. Now ignites as though dealing 16 to 24 Fire damage at Gem level 9 (previously 80-120), scaling to 83 to 124 Fire damage at Gem level 20 (previously 414-622). Incinerate Fuel can no longer be gained while using Incinerate. Incinerate ignites every 75ms, this will be described on the skill gem in a future patch shortly after 0.4.0.
* Iron Ward: Nova radius is now 6m (previously 1.8). Now Stores 160%-480% of mitigated Physical Damage (previously 65-145%).
* Killing Palm: Now grants a power charge if a cullable enemy dies while you are dashing to them. Now also quickly Dashes and Strikes additional valid targets.
* Lightning Arrow: No longer bypasses the charge-up time on Lightning Rod's burst. Instead, The burst caused by Lightning Arrow can occur once every 0.1 seconds. Projectile now converts 80% of Physical damage to Lightning damage (previously 40%). Beam now converts 100% of Physical damage to Lightning damage (previously 80%).
* Lightning Conduit: Now provides 10% more damage with Hits per 5% Shock Effect on Enemy (previously 20%). Quality now provides 0-20% More Lightning Damage, instead of 0-5% more damage with Hits per 5% Shock Effect on Enemy.
* Lightning Rod: The Limit of active Lightning Rods allowed is now 10 (previously 20).
* Lightning Warp: Explosion and Shocked Ground radius is now 3 metres (previously 4). Shocked ground now lasts 8 seconds (previously 10). New additional behaviour: If used on an enemy that is not under the Cull threshold, it will now apply a Debuff that will cause its normal warping behaviour automatically if the enemy falls under the Cull threshold while the Debuff is active.
* Lingering Illusion: Illusions now linger for 3 seconds (previously 1.2). Illusion now have 1% of your maximum Life (previously 15%). Lingering Illusion now causes its Illusions to drop a Remnant that grants a Power Charge on pickup, rather than granting a Power Charge when an Illusion was destroyed, these Remnants last for 5 seconds. Lingering Illusion now requires its Illusions to be destroyed by an enemy to drop its Remnant.
* Living Bomb: Now deals 21 to 31 Fire Damage at Gem level 3 (previously 18 to 28), scaling to 481 to 721 Fire Damage at Gem level 20 (previously 340 to 510).
* Magnetic Salvo: Explosion now converts 100% of Physical damage to Lightning damage (previously 40%).
* Mana Tempest: Now has Effects of Mana Tempest linger for 2 seconds after leaving the Tempest.
* Mirage Archer: Creating a Mirage now has a 10 second cooldown, the cooldown starts when a Mirage is created and is no longer reset by dodge rolling. You can now have multiple Mirages active at once. Mirage duration is now 5.4-6 seconds at gem levels 8-20 (previously 4.4-5).
* Mortar Cannon adjusted attack animation to begin later after summoning the cannon.
* Oil Grenade: Cooldown is now 4 seconds (previously 5). Oil and Oil ground duration is now 6 seconds (previously 5). Now deals 193-408% of Attack Damage (previously 77-163%). Oil Ground now has Once Ignited, Oil Ground adds 150% of this Attack's Fire Damage as unscalable Damage to the Ignite. Oil now Slows enemy movement speed by 40% (previously 20%).
* Perfect Strike: Now deals 157-343% of Attack Damage (previously 142-312%) at Gem levels 5-20.
* Permafrost Bolts: Now has Projectiles Pierce 2 targets at Gem level 1 scaling to Projectiles Pierce 5 targets at Gem level 24. Base projectile speed has been increased by 50%. Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Plasma Blast: Now has 50% increased Magnitude of Shock inflicted instead of 50% more Magnitude of Shock inflicted.
* Primal Strikes: Final Strike now has +20 to Melee Strike Range (previously +5). Final Strike now inflicts Elemental Exposure on Hit, lowering Total Elemental Resistances by 50% (previously 20%).
* Rain of Arrows: Now only Consumes one Frenzy Charge. Now deals 93-181% of Attack Damage (previously 88-132%) at Gem levels 9-20. Now Fires 150% more Arrows if a Frenzy Charge was consumed (previously 100%). Removed Fires 50% more Arrows per Frenzy Charge consumed.
* Raise Zombie: Creating a Zombie from a Power Charge now also creates 2 additional non-empowered Zombies. Empowered Zombie now deals 122-253% more damage with Hits at Gem levels 5-20 (previously 100).
* Rapid Assault: Spearheads Explosion now deals 249-546% of Attack Damage (previously 142-312%) at Gem levels 5-20.
* Reap: Now has a base critical hit chance of 14% (previously 11%)
* Rhoa Mount: No longer increases your Movement Speed. Now has 100% reduced Movement Speed penalty from using Skills while mounted (previously 80%). Now reserves 100 spirit (previously 60).
* Sacrifice: Now grants Minions Revive 46-40% more Slowly (previously 66-60%) at Gem levels 14-20.
* Skeletal Reaver: Now gain 6% increased attack speed per 2 rage, previously this was described on the gem but not functional.
* Shard Scavenger: Buff duration is now 3 seconds (previously 2). Minimum duration between consumptions is now 6.65-6.05 seconds at Gem levels 8-20 (previously 7.65-7.05).
* Shattering Palm: Now causes an explosion if the target dies while you are dashing to them.
* Shockchain Arrow: Projectile now converts 80% of Physical damage to Lightning damage (previously 20%). Shockchain Arrow no longer releases secondary beams that continue to split. Instead, the initial projectile now consumes Shock to create a Chaining secondary projectile, which creates a Lightning Rod in the ground near its last target after its final chain. This secondary projectile does not consume Shock on targets hit. Shockwave now deals 293-507% of Attack damage at Gem levels 11-20 (previously 306-572%).
* Shield Charge: Collision now deals 85-254% of Attack Damage (previously 73-217%) at Gem levels 3-20.
* Siege Cascade: Now has 100% more damage against Immobilised enemies. Quality is now +0-40% more damage against Immobilised enemies (previously 0-80%).
* Snipe: Icy blast now deals 644-2160% of Attack Damage at gem levels 3-20 (previously 560-1878%). Removed Heavy Blast and Heavy Stun interaction from the skill.
* Soul Offering: Spike duration is now 6 seconds (previously 4).
* page=Spark: Cold-Infused Spark now deals 7 to 11 Cold Damage at Gem level 1 (Unchanged), scaling up to 207 to 310 Cold Damage at Gem level 20 (previously 182 to 273). Cold-Infused Spark now deals 1 to 10 Lightning Damage at Gem level 1 (Unchanged), scaling up to 13 to 245 Lightning Damage at Gem level 20 (previously 11 to 216).
* Spear of Solaris: Removed Generates 100% of Monster Power as Glory for this Skill on Heavy Stunning an enemy. Now generates 1 Glory when you inflict Freeze, Shock or Ignite on an enemy.
* Spiral Volley: Now deals 146-206% of Attack Damage (previously 133-187%) at Gem levels 13-20.
* Staggering Palm: Projectiles now deal 61-204% of Attack Damage at Gem levels 3-20. Staggering Palm's Projectile Buff's duration will now only start decreasing after the first Projectile has been generated. Staggering Palm now grants its buff if a primed enemy is stunned or killed while you are dashing to them. Now also quickly Dashes and Strikes additional valid targets.
* Storm Lance: Frenzy-Charge-Empowered lance shocked ground duration is now 8 seconds (previously 6).
* Stormcaller Arrow: Projectile now converts 80% of Physical damage to Lightning damage (previously 40%). Bolt now has Shocks Enemies as though dealing 50% more Damage. Bolt now converts 100% of Physical damage to Lightning damage (previously 80%).
* Sunder: Now has 40% of base attack speed (previously 35%).
* Supercharged Slam: Now has an attack time override of 0.85 seconds (previously 1 second).
* Tempest Bell: Impact radius is now 2.1 metres (previously 1.8). Bell shockwave radius is now 2.6 metres (previously 2.4). Tempest Bell's Hitbox has been increased.
* Thunderous Leap: Now has 100% more chance to Shock at all levels.
* Toxic Domain: Now grants Regenerate 54-82 life per second at Gem levels 13-20 (previously 27-41). Pustule explosion mechanics are now consistent across skills, pustules have a base Detonation duration of 15 seconds which can be caused to Detonate faster by poisoning the pustules, resulting in a more violent explosion.
* Toxic Growth: Now has Limit 12 Pustules (previously 8). Now fires 4 Pustules (previously 8). Now has 100% of base Attack Speed (previously 80%).
* Vaulting Impact: Broken Stance (applied by Vaulting Impact) now has a 60-second duration and is removed after taking 10 Hits (previously uncapped number of Hits within a shorter duration). The amount of pre-mitigated Physical Damage stored by Broken Stance is now 10% (previously 5%). Vaulting Impact's Quality stat now increases the number of Hits Broken Stance takes before being removed by 0-2 (previously increased Broken Stance's duration 0-2s).
* Vine Arrow: Now gains +1 to Limit of Plants at Gem levels 12 and 19.
* Volcanic Fissure: Now deals 101-166% of Attack Damage (previously 88-145%) at Gem levels 7-20.
* Voltaic Grenade: Now has 3 uses (previously 2). Cooldown is now 4 seconds (previously 5).
* Voltaic Mark: No longer makes the target susceptible to Shock or causes an explosion. Instead, makes the target more susceptible to being Electrocuted, and on Electrocuting a marked target, grants you a Buff with which you Gain extra damage as Lightning damage, for a duration, or until you mark another target.
* Wave of Frost: Now can be used to cancel other actions. Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Whirling Assault: Baseline movement of Whirling Assault has been reworked to be more fluid. Now has +1 second to Total Attack Time (previously 1.4). Now has +14 to Melee Strike Range at all Gem levels. Now has +1% more Area of Effect per Gem level.
* Wind Dancer: Gale Force now deals 27%-82% of Attack Damage at Gem Levels 4-20 (previously 53%-163%).

### Unique Item Changes
* Grand Spectrums now roll "6% to all Elemental Resistances per socketed Grand Spectrum" on their page=Grand Spectrum (Sapphire) variant (previously 4%).
* Sandstorm Visage now has "Every Second, Inflicts Critical Weakness on enemies in your Presence for 15-20 seconds" (previously always 15 seconds).
* Mahuxotl's Machination now has "66-333% Increased Effect of Socketed Soul Cores" (previously 100%). Existing versions of this item can be made better or worse with a Divine Orb, good luck!
* The Adorned now has "0-150% Increased Effect of Jewel Socket Passive Skills Containing Corrupted Magic Jewels" (previously 0-100%).
* Assailum now has "200-300% Increased Armour and Evasion" (previously 50-100%).
* Perfidy now has "300-450% Increased Armour and Evasion" (previously 100-150%).
* Melting Maelstrom now has "Every 3 Seconds During Effect, Deal 100% of Mana Spent in Those Seconds as Chaos Damage to Enemies within 3 Metres" (previously 50% of Mana).
* Strugglescream now has "Can Have 3 Additional Instilled Modifiers" (previously 2).
* Xoph's Blood now has "Enemies in your presence have -25% to Fire Resistance" (previously -10%).
* Xoph's Blood now has "50-100% to Fire Resistance" (previously 30-40%).
* Choir of the Storm now has "50-100% to Lightning Resistance" (previously 20-30%).
* The Pandemonius now has "50-100% to Cold Resistance" (previously 20-30%).
* Controlled Metamorphosis no longer has "-23--3% To Chaos Resistance" This does not affect existing items.
* Svalinn now has "You take 0-20% of Damage From Blocked Hits" (previously 15-20%).
* Svalinn now has "200-300% Increased Armour" (previously 150 to 200%).
* Keeper of the Arc now has "150-250% Increased Armour and Energy Shield" (previously 100-150%).
* Keeper of the Arc now has "Take 40% Less Damage with Hits" and "Take 40% Less Damage over time" (previously 30% for both).
* Olroth's Resolve now has "Excess Life Recovery added as Guard for 20 seconds" (previously 10 seconds).
* Morior Invictus now has "300-400% Increased Armour, Evasion and Energy Shield" (previously 200-300%).
* Solus Ipse now has "150-200% Increased Armour, Evasion and Energy Shield" (previously 100-150%).
* Solus Ipse now has "You can socket 2 Additional Copies of Each Lineage Support Gems, in different Skills" (previously 1 Additional).
* Sine Aequo now has "100-150% Increased Armour, Evasion and Energy Shield" (previously 40-60%).
* Sine Aequo now has "Enemies Immobilised by you take 20% More Damage" (previously 25% Less Damage).
* Ab Aeterno now has "100-150% Increased Armour, Evasion and Energy Shield" (previously 60-80%).
* Mind of the Council now has "150-200% Increased Evasion and Energy Shield" (previously 60-90%).
* Indigon now has "100-140% Increased Energy Shield" (previously 60-100%).
* Defiance of Destiny now has "Recover 20-30% of Missing Life Before Being Hit By An Enemy" (previously 10-20%).
* Rathpith Globe now has "Non-Channelling Spells Have 3% Increased Critical Hit Chance per 100 Maximum Life" (previously 5%).
* The Hammer of Faith now has "300-350% Increased Physical Damage" (previously 250-300%).
* Lioneye's Glare now has "Barrageable Attacks with this Bow Repeat +2 Times If no Enemies are in your Presence" (previously 1 time).
* Doomfletch now has "Attacks with this Weapon Gain 100% of Physical Damage as Extra Damage of Each Element" (previously 50%).
* The Whispering Ice now has "+5-7 to Level of All Cold Spell Skills" (previously +2-4).
* The Whispering Ice now has "5-10% Increased Intelligence" (previously 5-15%).
* The Whispering Ice now has "2% Increased Spell Damage per 10 Intelligence" (previously 4%).
* The Whispering Ice now has "Inflicts Elemental Exposure on hit, Lowering Total Elemental Resistances By 50-60%" (previously 20-30%).
* The Covenant now has "Skills Gain A Base Life Cost Equal to 100% Of Base Mana Cost" (previously 50%).
* The Covenant now has "10% of Spell Damage Leeched As Life" (previously 5%).
* The Covenant Now grants the Life Remnants skill. This change does not affect existing items.
* Silks of Veneration now no longer has "10-20% To All Elemental Resistances" - Existing Items will still have this modifier.
* Silks of Veneration now has "150-200% Increased Energy Shield" - Existing Items will not have this modifier.
* Cloak of Defiance now has "50-100% Increased Mana Regeneration Rate" (previously 50%).
* Cloak of Defiance now has "50% of Damage is Taken from Mana Before Life" (previously 30%).
* Voltaxic Rift now has "Adds 1 to 300-500 Lightning Damage" (previously 1 to 200-300).
* The Brass Dome now has "700-800% Increased Armour" (previously 400-500%).
* Maligaro's Virtuosity now also has "Your Critical Hit Chance cannot be Rerolled"'".
* The Coming Calamity now also has "Herald Skills deal 50 - 100% increased Damage".
* Ghostwrithe now has "35% of Maximum Life Converted to Energy Shield" (previously 25%).
* Cloak of Flame now has "+30-50 to Maximum Energy Shield" - This change does not affect existing items.
* Cloak of Flame now has "50% of Physical Damage Taken as Fire Damage" (previously 40%).
* Widow's Reign now has "Life that would be lost by taking Damage is instead Reserved until you take No Damage to Life for 3 Seconds" (previously 5 seconds).
* Lightning Coil now has "30-50% of Physical Damage From Hits Taken as Lightning Damage" (previously 20-40%).
* Voll's Protector now has "150-200% Increased Armour and Energy Shield" (previously 100-150%).
* Voll's Protector now drops on the Plated Vestments base-type (previously Ironclad Vestments) - Existing items will not have this change.
* The Surrender now drops on the Vaal Tower Shield base-type (previously Stone Tower Shield) - Existing items will not have this change.
* Couture of Crimson now has "10-15% Increased Maximum Life" (previously 25% reduced).
* Sacrosanctum now has "10-20% of Damage Taken Recouped as Life" (previously 5-10%).
* Sierran Inheritance now has "All Damage Taken From Hits Contributes To Magnitude of Chill Inflicted on you" - Existing items will not have this change.
* Morior Invictus now has "+10-14 to Spirit Per Socket Filled" (previously 6-10). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+8-10% to All Elemental Resistances Per Socket Filled" (previously 5-7). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+5-7 to All Attributes Per Socket Filled" (previously 4-6). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+45-60 to Maximum Life Per Socket Filled" (previously 25-40). Existing items can be updated using a Divine Orb.
* Morior Invictus now has ""+50-60 to Maximum Mana Per Socket Filled"" (previously 20-30). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+10-13% to Chaos Resistance Per Socket Filled" (previously 7-10%). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+9-12% Increased Global Defences Per Socket Filled" (previously 6-10%). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+8-12 Life Regeneration Per Second Per Socket Filled" (previously 4-6). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "Hits Against You Have 15-20% Reduced Critical Damage Bonus Per socket Filled" (previously 10-15). Existing items can be updated using a Divine Orb.
* Morior Invictus now has "+70-90 to Stun Threshold Per Socket Filled" (previously 40-60). Existing items can be updated using a Divine Orb.
* Hyrri's Ire now no longer has "25% Increased Chill Duration on Enemies". Existing items will not have this change.
* Hyrri's Ire now no longer has "Adds 13-20 to 21-31 Cold Damage To Attacks". Existing items will not have this change.
* Hyrri's Ire now has "Gain 15-25% of Damage As Extra Cold Damage". Existing items will not have this change.
* Hyrri's Ire now has "25% Increased Freeze Duration On Enemies". Existing items will not have this change.
* Queen of the Forest now Increases Movement Speed by 25%, plus 1% per 600 Evasion Rating, up to a maximum of 75%. Other Modifiers to Movement Speed except for Sprinting do not apply (previously did not have the constant 25%, was and uncapped, was per 800, and Sprinting was not an exception) 800) This change does not affect existing items other than to apply the cap and the constant 25% increase, but the per Evasion rating value, which value will not be changed on existing items. This value can be updated using a Divine Orb.
* Thunderfist's {{sl|Crackling Palm}} skill now has 15% base Critical Hit chance (previously 5%) and deals 40% more Lightning Damage at all levels.
* Adonia's Ego {{sl|Pinnacle of Power}} skill now grants 15% more Elemental Damage per Power Charge Consumed (previously 8).
* Lightning Coil's {{sl|Valako's Charge}} skill now has its Bolts Chain 2 additional times and deal 100% more Lightning Damage at all levels.
* Perfidy now has 10-30% chance to Avoid Physical Damage from Hits (previously 10-40). Existing items can be made worse with a Divine Orb.
* Perfidy now has 10-30% chance to Avoid Chaos Damage from Hits (previously 10-40). Existing items can be made worse with a Divine Orb.
* Perfidy now has 10-30% chance to Avoid Fire Damage from Hits, 10-30% chance to Avoid Cold Damage from Hits and 10-30% chance to Avoid Lightning Damage from Hits. This change does not affect existing items.
* Skin of the Loyal now has Elemental Ailment Threshold is increased by Uncapped Chaos Resistance (from Overcapped resistance), Armour is increased by Uncapped Fire Resistance (from Overcapped resistance), Energy Shield is increased by Uncapped Cold Resistance (from Overcapped resistance) and Evasion Rating is increased by Uncapped Lightning Resistance (from Overcapped resistance).
* Choir of the Storm's {{sl|id=UniqueBreachLightningBoltPlayer}} skill now has 5 Cooldown uses (previously 1).
* Olrovasara now has On Hitting an enemy, gains maximum added Lightning damage equal to the enemy's Power for 20 seconds, up to a total of 500 (previously 6 seconds).
* The Dusk Vigil Unique Staff now provides 80-120% increased Spell Damage (previously 60-80%). Existing items can be updated Using a Divine Orb.
* The Dusk Vigil Unique Staff now provides 30-50% of damage as extra fire. Existing items will not have this mod.
* The Taryn's Shiver Unique Staff now provides 80-120% increased Spell Damage (previously 80-120% increased Cold Damage). Existing items will not have this mod.
* The Taryn's Shiver Unique Staff now provides Enemies Frozen by you take 100% increased Damage (previously 50%) and 30% increased freeze buildup (previously 100%). Existing items can be updated Using a Divine Orb.
* The Earthbound Unique Staff now provides 80-120% increased Spell Damage (previously 80-120% increased Lightning Damage), and also provides 20-40% increased shock chance. Existing items will not have these mods.
* The Searing Touch Unique Staff now provides "Ignites Spread to other Enemies that stay within 1.5 metres for 1 second". Existing items will not have this mod.
* Carnage Heart now has "100-200% Increased Amount of Life Leeched" (previously 100%). Existing items can be updated using a Divine Orb.
* The Anvil now has "+5-10% to Maximum Block Chance" (previously 3-5%). Existing items can be updated using a Divine Orb.
* Seeing Stars now drops on the Marching Mace base-type (previously Plated Mace). Existing items will not have this change.
* Seeing Stars now has "Adds 1-5 to 66-90 Lightning Damage" (previously 1 to 40-45). Existing items will not have this change.
* Seeing Stars now has "Adds 24-31 to 36-46 Cold Damage" (previously 12-16 to 22-25). Existing items will not have this change.
* Dream Fragments now has "10-15% Increased Maximum Mana" (previously 10%). Existing items can be updated using a Divine Orb.
* Treefingers now has "+15-20 to Strength". Existing items will not have this change.
* Ghostmarch now has "15% Increased Movement Speed". Existing items will not have this change.
* Greymake now drops with 4 Augment Sockets. Existing items will not have this change.
* Powertread now has "15-20% Increased Movement Speed" (previously 10-15%). Existing items can be updated using a Divine Orb.
* The Bringer of Rain now drops with 4 Augment Sockets. Existing items will not have this change.
* Effigy of Cruelty now has "40-50% Increased Spell Damage" (previously 60-80%). Existing items can be updated using a Divine Orb.
* The Bringer of Rain now has "This Item Gains Bonuses from Socketed Items as though it was a Body Armour". Existing items will not have this change.
* Hyrri's Ire now has "200-250% Increased Evasion Rating" (previously 100-130%). Existing items can be updated using a Divine Orb.
* Rathpith Globe now has "Non-Channelling Spells Deal 6% Increased Damage per 100 Maximum Life" (previously 10%). Existing items can be updated using a Divine Orb.
* The Vertex no longer has "Equipment and Skill Gems have 50% reduced Attribute Requirements". It now either generates with "Equipment has 100% reduced Attribute Requirements" or "Skill Gems have 100% reduced Attribute Requirements". It also now has no Attribute Requirements. These changes do not affect existing versions of the item.
* Indigon now has "10-15% Increased Spell Damage for Each 200 Total Mana You Have Spent Recently" (previously 35-50%). Existing items can be updated using a Divine Orb.
* Indigon now has "5-10% Increased Cost of Skills for Each 200 Total Mana Spent Recently" (previously 35-50%). Existing items can be updated using a Divine Orb.
* The Last Lament unique crossbow now only prevents the final loaded bolt from being consumed if the character actually sacrifices life.
* The Lethal Draw now has "Bow Attacks Consume 10% Of Your Maximum Life Flask Charges if Possible To Deal Added Physical Damage Equal to 5-10% Of Flask's Life Recovery Amount" (previously 5% of Flask's Life Recovery Amount). Existing items can be updated using a Divine Orb.
* The Hateforge Unique now has "300-400% increased Armour" (previously 50-80%), existing items can be updated using a Divine Orb. Now has Gain a random charge on reaching maximum Rage, no more than once every 3-6 seconds (previously 1-3 charges). It now also rolls "Gain 3-6 Rage on Hit", this change does not affect existing versions of the item.
* Sands of Silk page=Blink (Sands of Silk) skill now has 3 Cooldown Uses (previously 1).
* Prism Guardian now has "1% increased Spirit Reservation Efficiency of Buff Skills per 100 Maximum Life" instead of "+1 to Maximum Spirit per 25 Maximum Life". Prism Guardian now has "+50 to Spirit". These changes do not affect existing items.
* The Unborn Lich now rolls 4 desecrated modifiers (previously 3).
* Grip of Kulemak has had many of its modifier ranges buffed.
* The Sacrifice of Blood Keystone granted by the Undying Hate Unique now grants Regenerate 1 Life per second per 16 Life spent in the past 4 seconds (previously 1 Life per second per 8 Life spent in the past 8 seconds). Now has 20% more Life Cost of Skills (previously 50%).

### Item Changes
* Omen of Homogenising Exaltation and the Omen of Homogenising Coronation have been disabled from dropping. Existing items are still functional.
* Rune Sockets have been renamed to Augment Sockets.
* Non-jewel items that go into Augment Sockets have been renamed from Socketables to Augments.
* Existing Augment Talismans have been renamed to Idols.
* Existing items that have invalid Augment Sockets from the following Limit changes will be unable to be used until the Sockets are once again valid.
* Hedgewitch Assandra's Rune of Wisdom is now Limited to: 1.
* Saqawal's Rune of the Sky is now Limited to: 1.
* Fenumus' Rune of Agony is now Limited to: 1.
* Farrul's Rune of Grace is now Limited to: 1.
* Farrul's Rune of the Chase is now Limited to: 1.
* Craiceann's Rune of Warding is now Limited to: 1, now grants Body Armours: 50% reduced effect of Curses on you (previously 40).
* Saqawal's Rune of Memory is now Limited to: 1.
* Saqawal's Rune of Erosion is now Limited to: 1, now grants Helmets: 25% increased Exposure Effect (previously 20).
* Farrul's Rune of the Hunt is now Limited to: 1.
* Craiceann's Rune of Recovery is now Limited to: 1.
* Courtesan Mannan's Rune of Cruelty is now Limited to: 1, now grants Gloves: 20% increased Magnitude of Damaging Ailments you inflict (previously 15).
* Thane Grannell's Rune of Mastery is now Limited to: 1, now grants Gloves: 30% increased Magnitude of Non-Damaging Ailments you inflict (previously 20).
* Fenumus' Rune of Spinning is now Limited to: 1.
* Countess Seske's Rune of Archery is now Limited to: 1.
* Thane Girt's Rune of Wildness is now Limited to: 1.
* Fenumus' Rune of Draining is now Limited to: 1.
* Thane Myrk's Rune of Summer is now Limited to: 1.
* Lady Hestra's Rune of Winter is now Limited to: 1.
* Thane Leld's Rune of Spring is now Limited to: 1.
* The Greatwolf's Rune of Claws is now Limited to: 1.
* The Greatwolf's Rune of Willpower is now Limited to: 1.
* Idol of Sirrius is now Limited to: 1.
* Idol of Thruldana is now Limited to: 1.
* Idol of Grold is now Limited to: 1, now grants Gloves: 20% increased total Power counted by Warcries (previously 15).
* Idol of Eeshta is now Limited to: 1, now grants Helmets: 12% increased Cost Efficiency (previously 10).
* Idol of Egrin is now Limited to: 1, now grants Helmets: Enemies you Curse take 6% increased Damage (previously 5).
* Idol of Maxarius is now Limited to: 1.
* Idol of Ralakesh is now Limited to: 1, now grants Helmets: 8% increased Reservation Efficiency of Minion Skills (previously 6).
* Hayoxi's Soul Core of Heatproofing is now Limited to: 1, now grants +40% of Armour also applies to Cold Damage (previously 30).
* Zalatl's Soul Core of Insulation is now Limited to: 1, now grants +40% of Armour also applies to Lightning Damage (previously 30).
* Topotante's Soul Core of Dampening is now Limited to: 1, now grants +40% of Armour also applies to Fire Damage (previously 30).
* Atmohua's Soul Core of Retreat is now Limited to: 1.
* Quipolatl's Soul Core of Flow is now Limited to: 1.
* Tzamoto's Soul Core of Ferocity is now Limited to: 1.
* Uromoti's Soul Core of Attenuation is now Limited to: 1.
* Opiloti's Soul Core of Assault is now Limited to: 1.
* Guatelitzi's Soul Core of Endurance is now Limited to: 1.
* Xopec's Soul Core of Power is now Limited to: 1.
* Estazunti's Soul Core of Convalescence is now Limited to: 1, now grants Boots: 12% increased speed of Recoup Effects (previously 10), Helmets: 8% of Damage taken Recouped as Life (previously 6).
* Tacati's Soul Core of Affliction is now Limited to: 1, now grants Enemies you Curse have -5% to Chaos Resistance (previously 4).
* Cholotl's Soul Core of War is now Limited to: 1.
* Citaqualotl's Soul Core of Foulness is now Limited to: 1.
* Xipocado's Soul Core of Dominion is now Limited to: 1.
* Greater Rune of Nobility now grants 10% chance to inflict Elemental Exposure instead of Lightning Exposure.
* The modifiers for "Bow Attacks fire X additional Arrows" on Bows have been disabled.
* A new modifier has been added to Bows " +X% Surpassing Chance to fire an additional arrow":
** "of Surplus" (25 - 50%)
** "of Splintering" (75 - 100%)
** "of Shards" (125 - 150%)
** "of Many" (175 - 200%)
* Spell Damage, Specific Damage Type, Damage as Extra Elemental Damage mods on Staves are now 33% stronger on average. Existing items can be updated using a Divine Orb.
* Magnitude of Damaging Ailments desecrated mod on staves now rolls from 40 to 64 (previous 31 to 49). Existing items can be updated using a Divine Orb.
* Spell Damage with Spells that cost life desecrated mod on Staves now rolls from 121 to 154 (previously 91 to 116).
* Foci can no longer roll the top 2 tiers of spell damage and specific damage modifiers.
* Cultist Focus now provides 53 Energy Shield (previously 49).
* Druidic Focus now provides 58 Energy Shield (previously 52).
* Leyline Focus now provides 66 Energy Shield (previously 58).
* Sacred Focus now provides 75 Energy Shield (previously 63).
* Tasalian Focus now provides 85 Energy Shield (previously 68).
* Totemic Greatclub now has "Warcries Empower an additional attack" (previously Crushes Enemies on Hit), and now has 77-105 damage (previously 73-99). Existing items will not have this implicit.
* Forge Maul now has the implicit modifiers "Crushes Enemies on Hit" and now has 26-35 damage (previously 29-39). Existing items will not have this implicit.
* Anvil Maul now has the implicit modifiers "Crushes Enemies on Hit" and now has 101-136 damage (previously 112-151). Existing items will not have this implicit.
* Oak Greathammer now has 16-30 damage (from 14-26) has 1 attacks per second (previously 1.05), this is a ~10% damage increase. Increased stun build up implicit has been lowered to 20-40% (previously 30-50%) to compensate.
* Ironwood Greathammer now has 105-196 damage (from 94-174) and has 1 attacks per second (previously 1.05).
* Cultist Greathammer now has 36-49 damage (from 32-43) and Fanatic Greathammer now has 101-137 damage (from 89-120).
* Crumbling Maul now has 8% critical strike chance (previously 5%).
* Disintegrating Maul now has 8% critical strike chance (previously 5%) and deals 92-112 damage (previously 93-114).
* Ruination Maul now has 8% critical strike chance (previously 5%) and deals 104-127 damage (previously 113-138).
* Ironhead Spear now deals 9-12 damage (from 7-13).
* Steelhead Spear now deals 33-44 damage (from 27-50).
* Winged Spear now has 1.7 attack speed (previously 1.65).
* War Spear now deals 16-27 damage (from 14-26).
* Flying Spear now deals 46-77 damage (from 41-76).
* Forked Spear now has 1.55 Attacks per second (previously 1.6), and now deals 13-38 damage (previously 17-32).
* Branched Spear now has 1.55 Attacks per second (previously 1.6), and now deals 23-69 damage (previously 31-58).
* Pronged Spear now has 1.55 Attacks per second (previously 1.6), and now deals 30-89 damage (previously 40-75).
* Barbed Spear, Jagged Spear and Spiked Spear now have 1.5 attacks per second (previously 1.6), 6% base critical hit chance (previously 6.5%) and have gained the implicit "Bleeding you inflict deals damage 10-20% faster". Existing items will not have this implicit.
* Broad Spear now has 1.4 attacks per second (previously 1.5), and now deals 32-48 damage (previously 26-48). It now gained the implicit "25% increased melee strike range with this weapon". Existing items will not have this.
* Grand Spear now has 1.4 attacks per second (previously 1.5), and now deals 56-85 damage (previously 46-85). It now gained the implicit "25% increased melee strike range with this weapon". Existing items will not have this.
* Crossblade Spear now has 1.6 attacks per second (previously 1.55), now deals 25-52 damage (previously 28-51) and now has the Implicit "Prevent +3-7% of damage previously deflected hits". Existing items will not have this implicit.
* Seaglass Spear now has 1.6 attacks per second (previously 1.5) and now deals 29-53 damage (previously 31-57).
* Akoyan Spear now has 1.6 attacks per second (previously 1.5) and now deals 39-72 damage (previously 43-80).
* Endgame versions of Winged Spear and Crossblade Spear have been added.
* Gothic Quarterstaff now has 12% critical hit chance (previously 11.5%).
* Sinister Quarterstaff now has 12% critical hit chance (previously 11.5%), and now deals 55-91 damage (previously 55-92).
* Barrier Quarterstaff, Guardian Quarterstaff and Aegis Quarterstaff now have 12-18% chance to block (previously 10-15%). You can update existing items with a divine orb.
* Hefty Quarterstaff now has 1.3 attacks per second (previously 1.35), now deals 39-81 damage (previously 39-80), and now has the implicit "20-50% chance to Daze on Hit". Existing items will not have this implicit.
* A new endgame quarterstaff has been added with the same implicit as Hefty Quarterstaff.
* Cultist Bow now deals 22-36 physical damage (previously 10-17) and 7-19 chaos damage (previously 19-37). You can use a divine orb if you want a worse implicit.
* Adherent Bow now deals 35-59 physical damage (previously 21-34) and 14-32 chaos damage (previously 31-59). You can use a divine orb if you want a worse implicit.
* Fanatic Bow now deals 48-80 physical damage (previously 42-70) and 28-64 chaos damage (previously 43-71). You can use a divine orb if you want a worse implicit.
* Dualstring Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow), and now deals 19-35 damage (previously 16-31).
* Twin Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow).
* Gemini Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow).
* The Lesser Essence of Haste now adds (8-10)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Essence of Haste now adds (11-13)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Greater Essence of Haste now adds (14-16)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Perfect Essence of Sorcery now cannot be applied to Foci. (Now only Wands and Staves).
* The 'of the Mage' modifier (+1 to all Spell Skill levels) on Focus and Amulet now has a level requirement of 10 (previously 5). Note, this will change the level Requirements of existing Items.
* The 'of Coals' Modifier on Staves now grants +1 level to Fire Spells (from +2), this also applies to the equivalent Modifiers for Cold, Lightning, Chaos and Physical on Staves. Existing Items will not be affected by this change unless a Divine Orb is used.
* The 'of Cinders' Modifier on Staves now grants +2 to level of Fire Spells (from +3), this also applies to the equivalent Modifiers for Cold, Lightning, Chaos and Physical on Staves. Existing Items will not be affected by this change unless a Divine Orb is used.
* The 'of Flames' Modifier on Staves now grants +3 to +4 level of Fire Spells (from +4), this also applies to the equivalent Modifiers for Cold, Lightning, Chaos and Physical on Staves. Existing Items will not be affected by this change unless a Divine Orb is used.
* The 'of the Mage' Modifier on Staves now grants +1 level to Spells (from +2). Existing Items will not be affected by this change unless a Divine Orb is used.
* The 'of the Enchanter' Modifier on Staves now grants +2 to level of Fire Spells (from +3). Existing Items will not be affected by this change unless a Divine Orb is used.
* The 'of the Evoker' Modifier on Staves now grants +3 to +4 level of Fire Spells (from +4). Existing Items will not be affected by this change unless a Divine Orb is used.
* Perfect Essence of Battle now grants +3 to Level of all attack skills on one handed melee weapons and bows (from +4). You can make your item worse with a Divine Orb.
* Perfect Essence of Battle now grants +5 to Level of all attack skills on two handed melee weapons and crossbows (from +6). You can make your item worse with a Divine Orb.
* Lesser Essence of Sorcery now grants 69-88% increased Spell Damage (previously 50-64). Existing items can be updated using a Divine Orb. 50-64).
* Essence of Sorcery now grants 109-128% increased Spell Damage (previously 80-94). Existing items can be updated using a Divine Orb. 80-94).
* Greater Essence of Sorcery now grants 149-188% increased Spell Damage (previously 110-129). Existing items can be updated using a Divine Orb. 110-129).
* The Perfect Essence of Battle now grants +3 to Level of all attack skills on one handed melee weapons and bows (from +4). You can make your item worse with a Divine Orb.
* The Perfect Essence of Battle now grants +5 to Level of all attack skills on two handed melee weapons and crossbows (from +6). You can make your item worse with a Divine Orb.
* Corsair Coat now grants 5% increased Movement Speed instead of reduced Movement Speed Penalty from using Skills while moving.
* Farrul's Rune of Grace now grants 8% increased Deflection Rating while moving instead of reduced Movement Speed Penalty from using Skills while moving.
* Grip of Kulemak can no longer roll reduced Movement Speed Penalty from using Skills while moving.
* The Desecrated modifier on Amulets that granted Skills a chance to not consume Glory, now instead grants 20-30% chance for Skills to retain 40% of Glory on use. This affects existing items with these modifiers, and can be updated to the new values with a Divine Orb.
* The Desecrated modifier granting reduced Movement Speed Penalty from using Skills has been removed.
* Added a Relic Locker to every end-of-floor Reward room in the Trial of the Sekhemas.
* Relic modifier "Light-footed" can no longer roll.
* Relic modifier "Acrobatic" now grants "Traps deal (7-5)% reduced Damage" (previously 15-12%).
* Relic modifier "Limber" now grants "Traps deal (10-8)% reduced Damage" (previously 15-12%).
* Rabbit Idol now grants 5% increased Rarity of Items found (from 8%).
* Curse Area of Effect Mods on Jewels have been reduced. Regular Jewels now grant 8-12% Curse Area of Effect (previously 15-25%) and Timeless Jewels now grant 3-6% (previously 6-12%).

### Endgame Changes
Maps no longer scale pack size as you increase in tier, they instead increase non-unique monster Effectiveness. Effectiveness grants monsters increased life, increased experience granted and increased quantity of items dropped. Tablets now have a maximum of 4 modifiers. To unlock the ability to craft a tablet beyond 2 modifiers you need to have defeated the Arbiter of Ash.

* Arbiter of Ash no longer drops a rare corrupted Tablet.
* The Arbiter of Ash will now phase transition at a lower life threshold and will heal to full during the transition.
* All Tablet modifiers that would roll on the generic "Precursor Tablet" can now roll on all tablet basetypes. The following Tablet modifiers have been disabled:
** "Plundering" granting "4 to 10% increased Quantity of Items found in Map".
** "of the Pursuit" granting "Delirious Monsters Killed in Map provide 10 to 30% increased Reward Progress".
** "of Envy" granting "Delirium Encounters in affected Map have 8 to 24% chance to generate an additional Reward".
* Added new Tablet modifiers:
** "Challenger's" which grants "7 to 11% increased Effectiveness of Monsters in your Maps".
** "of Contest" which grants "Unique Monsters in your Maps have 1 additional Rare Modifier".
* Re-enabled the following modifier:
** "of Undertaking" which grants "Map has 1 to 2 additional random Modifiers".
* The following Tablet modifiers have been buffed:
** "Collector's" now grants "18 to 30% increased Rarity of Items found in Map" (previously 10 to 30%).
** "Breeding" now grants "6 to 10% increased Pack Size in Map" (previously 4 to 10%).
** "Teeming" now grants "Map has 50 to 70% increased Magic Monsters" (previously 25 to 70%).
** "Brimming" now grants "Map has 25 to 40% increased number of Rare Monsters" (previously 15 to 40%).
** "Bountiful" now grants "25 to 40% increased Gold found in Map" (previously 15 to 40%).
** "Elevated" now grants "10 to 20% increased Experience gain in Map" (previously 5 to 20%).
** "Treasurer's" now grants "Map contains 2 to 3 additional Rare Chests" (previously 1 to 3).
** "of the Cartographer" now grants "30 to 50% increased Quantity of Waystones found in Map" (previously 20 to 50%).
** "of the Nemesis" now grants "Rare Monsters in Map have a 50 to 80% chance to have an additional Modifier" (previously 30 to 80%).
** "of Shrines" now grants "Map has 70 to 100% increased chance to contain Shrines" (previously 50 to 100%).
** "of Strongboxes" now grants "Map has 70 to 100% increased chance to contain Strongboxes" (previously 50 to 100%).
** "of the Essence" now grants "Map has 70 to 100% increased chance to contain Essences" (previously 50 to 100%).
** "of Spirits" now grants "Map has 70 to 100% increased chance to contain Azmeri Spirits" (previously 50 to 100%).
** "of the Exile" now grants "Map has 35 to 50% increased chance to contain Rogue Exiles" (previously 25 to 50%).
** "of the Summoning" now grants "Map has 35 to 50% increased chance to contain a Summoning Circle" (previously 25 to 50%).
** "of the Horde" now grants Breaches in Map spawn 40 to 70% increased Magic Monsters" (previously 25 to 70%).
** "of the Invasion" now grants Breaches in Map have 5 to 10% increased Monster density" (previously 4 to 10%).
** "of the Domain" now grants "15 to 30% increased Quantity of Breach Splinters dropped by Breach Monsters in Map" (previously 10 to 30%).
** "of Rupturing" now grants "Map has 6 to 10% chance to contain three additional Breaches" (previously 4 to 10%).
** "of Fissuring" now grants "Map has 15 to 30% chance to contain an additional Breach" (previously 10 to 30%).
** "of Verisium" now grants "15 to 30% increased quantity of Expedition Artifacts dropped by Monsters in Map" (previously 10 to 30%).
** "of the Detonator" now grants "15 to 30% increased Expedition Explosive Placement Range in Map" (previously 10 to 30%).
** "of the Demolition" now grants "15 to 30% increased Expedition Explosive Radius in Map" (previously 10 to 30%).
** "of Knowledge" now grants "15 to 30% increased Quantity of Expedition Logbooks dropped by Runic Monsters" (previously 10 to 30%).
** "of Ancient Fiends" now grants "25 to 40% increased number of Rare Expedition Monsters in Map" (previously 15 to 40%).
** "of Relics" now grants "12 to 18% increased Effect of Expedition Remnants in Map" (previously 6 to 18%).
** "of Runes" now grants "Map contains 15 to 30% increased number of Runic Monster Markers" (previously 10 to 30%).
** "of the Simulacrum" now grants "15 to 30% increased Stack size of Simulacrum Splinters found in Map" (previously 10 to 30%).
** "of Madness" now grants "Delirium in Map increases 15 to 30% faster with distance from the mirror" (previously 10 to 30%).
** "of Persecution" now grants "Delirium Monsters in Map have 15 to 30% increased Pack Size" (previously 10 to 30%).
** "of Mirrors" now grants "Delirium Fog in Map spawns 15 to 30% increased Fracturing Mirrors" (previously 10 to 30%).
** "of Freeze Time" now grants "Slaying Rare Monsters in Map pauses the Delirium Mirror Timer for 3 to 5 seconds" (previously 2 to 5).
** "of Phobia" now grants "Delirium Encounters in Map are 15 to 30% more likely to spawn Unique Bosses" (previously 10 to 30%).
** "of Sacrifice" now grants "Monsters Sacrificed at Ritual Altars in Map grant 18 to 30% increased Tribute" (previously 10 to 30%).
** "of the Appeal" now grants "Favours Deferred at Ritual Altars in Map reappear 25 to 40% sooner" (previously 15 to 40%).
** "of the Foundling" now grants "Revived Monsters from Ritual Altars in Map have 35 to 70% increased chance to be Magic" (previously 25 to 70%).
** "of the Cult" now grants "Revived Monsters from Ritual Altars in Map have 25 to 40% increased chance to be Rare" (previously 15 to 40%).
** "of Omens" now grants "Ritual Favours in Map have 35 to 70% increased chance to be Omens" (previously 25 to 70%).
** "of Pathways" now grants "18 to 30% increased Quantity of Waystones dropped by Map Bosses" (previously 10 to 30%).
** "of Conquering" now grants "Map Bosses grant 40 to 80% increased Experience" (previously 20 to 80%).
** "of Treasure" now grants "35 to 60% increased Rarity of Items dropped by Map Bosses" (previously 20 to 60%).
** "of Hoards" now grants "13 to 20% increased Quantity of Items dropped by Map Bosses" (previously 10 to 20%).
** "of the Horde" now grants "Abysses in Map spawn 20 to 30% increased Monsters" (previously 15 to 30%).
* The "of Fleeting" map modifier can now only roll on Tier 11+ Waystones and has a value of 10-15% (previously 21-25%).
* The Xesht's Madness Breach Atlas Notable no longer provides "Rare Breach Monsters in your Maps have the Soul Eater Modifier", instead provides Rare Breach Monsters have Onslaught and Rare Breach Monsters have 50% increased Effectiveness.
* The Prayer for Wealth Atlas Passive has been removed, due to Greed Shrines no longer being available.
* The High Road no longer provides "Waystones found have 20% chance to be a tier higher", now provides "10% chance for Waystones found in your Maps to be Rare and Corrupted".
* The Get out of my head! and The mirrors... the mirrors! Delirium Atlas Notables have swapped places.
* The Get out of my head! Delirium Atlas Notable has been reworked, it now provides Magic Monsters in your Maps have +25% chance to have an additional Delirium Modifier and 100% increased Rarity of Items dropped by Magic Monsters in Maps with multiple Delirium Modifiers.
* The Isn't it tempting? Delirium Atlas Notable has been reworked, it now provides Currency which drops from Delirium Monsters in your Maps is stolen by the Map Boss, Each stolen Currency has a +20% chance to be Duplicated upon defeating the Map Boss if under the affects of Delirium.
* The It's not real, it's not real! Delirium Atlas Notable has been reworked, it now provides Rare Monsters always Manifest Delirium Demons in your Maps, 10% increased Quantity of Items dropped by Rare Monsters with Manifested Delirium Demons in your Maps and Rare Monsters with Manifested Delirium Demons in your Maps grant 30% increased Experience.
* Waystones can no longer be instilled using Liquid Emotions.
* Improved the visuals of Delirium fog and added a radius around the player that improves clarity further, this radius has less of a desaturation effect and makes the fog thinner.
* Delirium no longer has the reward bar indicator, instead Delirium monsters have a chance to drop Liquid Emotions.
* Delirium Bosses have a guaranteed Liquid Emotion drop and an increased chance to drop higher tier Liquid Emotions.
* Boss Waves in the Simulacrum also drop a guaranteed Liquid Emotion with a chance of being a higher tier Liquid Emotion.
* Idol of Estazunti are no longer required to unlock Vaal Vault maps. Existing items will be deleted.
* The Vaults of Kamasa Unique Map chests are no longer affected by party bonuses.
* Removed camera zoom out on completion of tower maps.
* Added an objective icon for activating all checkpoints. When a player activates all checkpoints and completes the map, all map content minimap icons will be revealed.
* Removed Breach, Ritual, Delirium, and Expedition from the Map Legend as they no longer have icons shown on your Atlas (and instead can be found randomly in maps or added through the use of Precursor Tablets).

### Monster Changes
Bosses now have an Anti-Burst damage mechanic: Once a boss has finished it's emerge or becomes aggro the damage reduction period starts counting down. The damage reduction tapers down from full effect to no effect over the course of this duration. For every unit the boss moves from it's starting location the damage reduction will fall off even faster. Bosses which cannot or barely move have a shorter damage reduction period.

* Improved the visibility of the explosive fungus encountered in The Grim Tangle
* Improved the visibility of the explosive fungus spawned by the Fungal Proliferator monster type
* Improved the mid fight phase change sequence of the final Act 2 boss
* Improved the first phase change sequence of the final Act 4 boss
* Improved the behaviour of the Great White One boss.
* Made various improvements to Rogue Exile behaviour.
* Re-enabled the following Rogue Exiles; Taua, the Ruthless, Ulfred, the Afflicted, Drusian, the Artillerist and Doran, the Deft.
* The Blind Beast in Isle of Kin now drops a Blank Greater Rune. This can be exchanged with Dannig in Kingsmarch for a Greater Rune of your choosing (from a selection).
* The Blind Beast no longer drops a Bile-soaked Tome. Instead, the Dark Mists quest now grants a Mist-shrouded Tome (which grants two Weapon Set Passive Skill Points) in addition to its existing rewards (Uncut Skill Gem and Gold).
* You can now open a Town Portal in Olroth's arena after he has been defeated.
* Kosis's Lighting Barrage skill should no longer hit with 9 projectiles at point blank range.
* Adjusted the following monsters (and subsequently their spectre variant):
* Frost Wraith: Lowered Spectre Cost, Reduced Cooldown of some skills.
* Lightning Wraith: Lowered Spectre Cost.
* Vile Vulture: Improved Monster AI, Lowered Spectre Cost.
* Faridun Impaler: Improved Monster AI, Lowered Spectre Cost.
* Bramble Hulk: Improved Monster AI, Reduced Cooldown of some skills.
* Skeletal Reaper: Improved Monster AI, Rebalanced monster power resulting in a lower Spectre Cost.
* Cultist Archer: Improved Monster AI, Reduced Cooldown of some skills.
* Blackstrider: Rebalanced monster power resulting in a lower Spectre Cost, Improved Monster AI, Increased the Web Mortar skill damage, Reduced Cooldown of some skills.
* Mud Simulacrum: Slam damage is now more consistant, Reduced Cooldown of some skills.
* Werewolf Prowler: Slightly increased attack damage.
* Ancient Ezomyte: Adjusted the Lightning Arrow skill to correctly be Attack damage.
* Brimstone Crab: Reduced Cooldown of some skills.
* Mar Acolyte: Improved Monster AI, Reduced Cooldown of some skills.
* Quadrilla: Improved Monster AI.
* Iron Sharpshooter: Improved Monster AI, Reduced Cooldown of some skills.
* Iron Thaumaturgist: Improved Monster AI, Reduced Cooldown of some skills.
* Fungal Proliferator: Improved Monster AI, Reduced Cooldown of some skills.
* Vaal Guard's which throw Oil and Explosive Grenades now have an 11 second Cooldown on their Oil Grenade (previously 2 seconds).

### User Interface Changes
* Some interfaces that could not be panelled now allow dual cursors so both players can interact with a UI at the same time.
* Support gem compatibility of all equipped skills is now shown when hovering a support gem in the gemcutting interface.
* On the waypoint world map, selecting underground locations featured on the overworld map will now immediately teleport you to the selected location, instead of toggling to the underground map view.
* Added a 'quick search' feature to the Stat Filters in the Trade Market.
* Stackable items will no longer be merged into existing item stacks when ctrl-clicking items into Merchant's Tabs.
* Optimised item search for the in-game market browser.
* Your current Rage is no longer displayed in your buff bar. Instead, there is now a Rage meter next to the mana globe.
* The Cursor Size option has been changed to a slider.
* Added a new Cursor Tracking input option for keyboard and mouse users, which allows skills to continue updating their target location/direction even after the skill's input key is released. This is particularly impactful for skills such as Rolling Slam and Whirling Assault, but affects a wide variety of skills. By default this option is enabled in WASD mode and disabled in click to move mode.
* When switching between controller and keyboard in the character selection screen, the game will remember if you used WASD or not.
* Refactored Couch Coop player interfaces:
** Some interfaces that could not be panelled now allow dual cursors so both players can interact with a UI at the same time.
** Most player interfaces will now be panelled to minimise disruptions and to improve the gameplay flow in towns. Both players can have different panelled interfaces open at the same time.

### Microtransaction Changes
* The Wardrobe hideout decoration now visually indicates, and opens to your Wishlist page, when a Microtransaction you've previously wishlisted is on sale.
* Enabled the following existing Rare Finisher Effect microtransactions for use in Path of Exile 2: Aesir Lightning Rare Finisher Effect, Anchor Drop Rare Finisher Effect, Black Hole Rare Finisher Effect, Blackstar Meteor Rare Finisher Effect, Consuming Tentacle Rare Finisher Effect, Dragon Fire Rare Finisher Effect, Necrotic Flames Rare Finisher Effect, Shark Attack Rare Finisher Effect, Sulphite Shatter Rare Finisher Effect.
* Enabled the existing Cathedral Armour Set, Dreadspire Armour Set, Corsair Armour Set, Corsair Hood, Corsair Helmet, Abyss Core Armour Set, Abyss Core Crown, Siren Armour Set, Siren Hood, Harmonious Armour Set, Gargoyle Armour Set and Glimmerwood Hat microtransactions for use in Path of Exile 2.
* Enabled the existing Astral and Onyx Oblivion Weapon Effect microtransactions for use in Path of Exile 2.
* Enabled the existing Stygian and Ebony Character Effect microtransactions for use in Path of Exile 2.
* Enabled the existing Hummingbird Pet microtransaction for use in Path of Exile 2.
* Enabled the existing Gorgon Shield microtransaction for use in Path of Exile 2.
* Enabled the existing Celestial Wings and Jaeger Cloak microtransactions for use in Path of Exile 2.
* Enabled the existing Lightning Footprints microtransaction for use in Path of Exile 2.
* Enabled the existing Celestial Tree Hideout Decoration microtransaction for use in Path of Exile 2.
* Added a stash tab affinity for Abyss items.

### Bug Fixes
* Fixed a bug where effects that spread an Ignite were incorrectly just inflicting a single hit's worth of Flammability when it tried to spread, and only Igniting if flammability was high enough at that time.
* Fixed an issue where Lightning Warp could remove corpses of reviving monsters.
* Fixed a bug where Wind Dancer's nova did not scale with modifiers to area damage.
* Fixed a bug where Ravenous Swarm did not display correct Active Swarm Limit.
* Fixed a bug where Electrocuting Arrow was unable to hit enemies that were too short.
* Fixed a bug where multiple copies of Thornskin I or Thornskin II could be active at the same time.
* Fixed an issue that caused Blood Hunt's Blood Loss consumption explosion to sometimes deal the incorrect amount of damage.
* Fixed an issue where the visuals for Ice Nova weren't always matching the area in which it hit.
* Fixed a bug where the Smith of Kitava's manifest spear would only do damage on the first half of it's dash if the target was far away.
* Fixed Glory not generating while on a Rhoa Mount.
* Fixed bug where Glory generated from Rare or Unique monsters in your presence generated glory based on your current weapon set's passives instead of each weapon set's passives.
* Fixed a bug where Charged Staff did not have a Lightning tag.
* Fixed an issue preventing Living Lightning Support from being able to be Supported by certain gems.
* Fixed a bug where Perfection was only granting more hit damage rather than all damage.
* Fixed an issue that would cause Dark Effigy to have a longer-than-intended delay before firing its first projectile after being raised if there were only one valid target.
* Fixed a bug where Battershout Support wasn't working with Fortifying Cry nor Ancestral Cry.
* Fixed a bug where exposure applied by oil ground bypassed some defensive mechanics.
* Fixed a bug where Second Wind III Support wasn't working with {{sl|Demon Form}}. The life restoration now occurs when Demon Form is put on cooldown.
* Fixed a bug where Inhibitor Support was granting more damage per Infusion rather than per Infusion type.
* Fixed a bug where Unleash could not support Unearth.
* Fixed a bug that occurred with Heatshiver and some similar modifiers in cases where an enemy can be affected by multiple chills at the same time.
* Fixed a bug where Blasphemy did not display its icon while you have Show Aura Icons checked in the options menu.
* Fixed Ancestrally boosted slam effects not showing up when MTX are applied.
* Fixed an issue where the Controlled Metamorphosis Unique jewel could have its mod ranges roll beyond the values used to determine the radius. This will not fix jewels where this is already broken, but will prevent this from happening with any new rolls of the item.
* Fixed an issue where quest Soul Cores were not removed from the player when used in an Ultimatum encounter.
* Fixed a bug where gaining charges over time for Life Flasks or Mana Flasks would not fill both flasks when using the Waistgate Unique Belt with two Life Flasks or Mana Flasks equipped respectively.
* Fixed Whakapanu Island, Isle of Kin, Abandoned Prison and Treasure Map Fragment world markers to not appear before you've reached the area.
* Fixed an issue that could be caused when the bosses in The Cuachic Vault were defeated at the same time as soon as they became damageable.
* Fixed a bug where heavy stunning Krutog, Lord of Kin from behind would fail to play a heavy stun animation
* Fixed the Nameless Seer not automatically closing his shop after you take a Unique Item from him
* Fixed issue where character models could fail to display on the Character Select screen.
* Fixed Iron Count saying nothing on sorceress in character creation scene
* Fixed issue where couch co-op games were starting with P2 as party leader
* Fixed couch co-op bug causing issues with using the Horn of Vastiri.
* Fixed couch co-op issue with Caravan not stopping and exit remaining closed
* Fixed various client crashes.
* Fixed a bug where you couldn't pick up items or interact with objects while mounted on a Rhoa Mount.
* Fixed an instance in which you would gain the benefits of Rhoa Mount while you are dismounted.
* Fixed a bug where Ambrosia Support and Concoct Support were granting their full benefits when only a portion of their desired flask charge consumption could be fulfilled. Both supports now only consume flask charges if their desired amount can be fully fulfilled.
* Fixed an issue where in some cases Explosive Shot would remove Fully Broken Armour from enemies.
* Fixed a bug where fire infusion stats were not applying to Ice and Lightning Bolts of Firestorm.
* Fixed several bugs allowing stats affecting charge gain to effectively double dip. Chances to gain additional charges now only rolls before effects that change the type of change gained (such as Resonance keystone) - previously could roll twice, once before and once after. Similarly, both the above effects are only checked before effects that cause other things to gain your charges for you (such as Conduit keystone). This means only the original charge generator's stats affect the type and number of charges they give out in this way.
* Fixed a bug where Vaulting Impact and Thunderous Leap could not be animation cancelled.
{{Blockquote bottom}}

{{Blockquote top}}
### Updates for 8-12-2025
#### New Patch Notes
##### Player Changes
* When Parrying, you now hit all enemies in an area in front of you, in addition to the enemy who instigated the Parry.
* Parry now always hits the enemy you parried, regardless of distance.
* Sprinting no longer prevents heavy stun buildup decay.

##### Passive Skill Tree Changes
* Added some additional Parry-related passive nodes to the tree.
* Made changes to some existing Parry-related passive nodes, including additional Parry Debuff Magnitude.
* Falcon Dive now grants 1% Attack Speed per 400 Accuracy Rating, up to 20%. The node now grants 4% increased attack speed as well.
* Added two clusters with increased ailment chance to the Ranger and Monk sections of the tree.

##### Support Changes
* Disabled the Greatwood II support.
* Greatwood I is now a Lineage support, Cirel's Cultivation.
* Ambrosia I is now a Tier II support (previously Tier III).
* Added Ambrosia II as a Tier-III support, which consumes 35% of your Mana Flask's maximum charges, granting 1% of damage as extra Lightning damage per charge consumed.
* Ambrosia support is now Ambrosia I and consumes 14% of your Mana Flask's maximum charges, granting 2% of damage as extra Lightning damage per charge consumed (previously consumed 20% and granted 3% per charge consumed).
* Magnified Area II support gem no longer causes the supported Skill to deal less damage.

##### Unique Changes
* The Dusk Vigil Unique Staff now provides 80-120% increased Spell Damage (previously 60-80%). Existing items can be updated Using a Divine Orb.
* The Dusk Vigil Unique Staff now provides 30-50% of damage as extra fire. Existing items will not have this mod.
* The Taryn's Shiver Unique Staff now provides 80-120% increased Spell Damage (previously 80-120% increased Cold Damage). Existing items will not have this mod.
* The Taryn's Shiver Unique Staff now provides Enemies Frozen by you take 100% increased Damage (previously 50%) and 30% increased freeze buildup (previously 100%). Existing items can be updated Using a Divine Orb.
* The Earthbound Unique Staff now provides 80-120% increased Spell Damage (previously 80-120% increased Lightning Damage), and also provides 20-40% increased shock chance. Existing items will not have these mods.
* The Searing Touch Unique Staff now provides "Ignites Spread to other Enemies that stay within 1.5 metres for 1 second". Existing items will not have this mod.
* Carnage Heart now has "100-200% Increased Amount of Life Leeched" (previously 100%). Existing items can be updated using a Divine Orb.
* The Anvil now has "+5-10% to Maximum Block Chance" (previously 3-5%). Existing items can be updated using a Divine Orb.
* Seeing Stars now drops on the Marching Mace base-type (previously Plated Mace). Existing items will not have this change.
* Seeing Stars now has "Adds 1-5 to 66-90 Lightning Damage" (previously 1 to 40-45). Existing items will not have this change.
* Seeing Stars now has "Adds 24-31 to 36-46 Cold Damage" (previously 12-16 to 22-25). Existing items will not have this change.
* Dream Fragments now has "10-15% Increased Maximum Mana" (previously 10%). Existing items can be updated using a Divine Orb.
* Treefingers now has "+15-20 to Strength". Existing items will not have this change.
* Ghostmarch now has "15% Increased Movement Speed". Existing items will not have this change.
* Greymake now drops with 4 Augment Sockets. Existing items will not have this change.
* Powertread now has "15-20% Increased Movement Speed" (previously 10-15%). Existing items can be updated using a Divine Orb.
* The Bringer of Rain now drops with 4 Augment Sockets. Existing items will not have this change.
* Effigy of Cruelty now has "40-50% Increased Spell Damage" (previously 60-80%). Existing items can be updated using a Divine Orb.
* The Bringer of Rain now has "This Item Gains Bonuses from Socketed Items as though it was a Body Armour". Existing items will not have this change.
* Hyrri's Ire now has "200-250% Increased Evasion Rating" (previously 100-130%). Existing items can be updated using a Divine Orb.
* Rathpith Globe now has "Non-Channelling Spells Deal 6% Increased Damage per 100 Maximum Life" (previously 10%). Existing items can be updated using a Divine Orb.
* The Vertex no longer has "Equipment and Skill Gems have 50% reduced Attribute Requirements". It now either generates with "Equipment has 100% reduced Attribute Requirements" or "Skill Gems have 100% reduced Attribute Requirements". It also now has no Attribute Requirements. These changes do not affect existing versions of the item.
* Indigon now has "10-15% Increased Spell Damage for Each 200 Total Mana You Have Spent Recently" (previously 35-50%). Existing items can be updated using a Divine Orb.
* Indigon now has "5-10% Increased Cost of Skills for Each 200 Total Mana Spent Recently" (previously 35-50%). Existing items can be updated using a Divine Orb.
* The Last Lament unique crossbow now only prevents the final loaded bolt from being consumed if the character actually sacrifices life.

##### Item Changes
* Omen of Homogenising Exaltation and the Omen of Homogenising Coronation have been disabled from dropping. Existing items are still functional.
* Gothic Quarterstaff now has 12% critical hit chance (previously 11.5%).
* Sinister Quarterstaff now has 12% critical hit chance (previously 11.5%), and now deals 55-91 damage (previously 55-92).
* Barrier Quarterstaff, Guardian Quarterstaff and Aegis Quarterstaff now have 12-18% chance to block (previously 10-15%). You can update existing items with a divine orb.
* Hefty Quarterstaff now has 1.3 attacks per second (previously 1.35), now deals 39-81 damage (previously 39-80), and now has the implicit "20-50% chance to Daze on Hit". Existing items will not have this implicit.
* A new endgame quarterstaff has been added with the same implicit as Hefty Quarterstaff.
* Cultist Bow now deals 22-36 physical damage (previously 10-17) and 7-19 chaos damage (previously 19-37). You can use a divine orb if you want a worse implicit.
* Adherent Bow now deals 35-59 physical damage (previously 21-34) and 14-32 chaos damage (previously 31-59). You can use a divine orb if you want a worse implicit.
* Fanatic Bow now deals 48-80 physical damage (previously 42-70) and 28-64 chaos damage (previously 43-71). You can use a divine orb if you want a worse implicit.
* Dualstring Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow), and now deals 19-35 damage (previously 16-31).
* Twin Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow).
* Gemini Bow now has 1.15 Attacks per second (Previously 1.1), now has the implicit: +50% Surpassing chance to fire an additional Arrow (Previously Bow Attacks fire an additional arrow).

##### Microtransaction Changes
* Added a stash tab affinity for Abyss items.

##### Bug Fixes
* Fixed a bug where you couldn't pick up items or interact with objects while mounted on a Rhoa Mount.
* Fixed an instance in which you would gain the benefits of Rhoa Mount while you are dismounted.
* Fixed a bug where Ambrosia Support and Concoct Support were granting their full benefits when only a portion of their desired flask charge consumption could be fulfilled. Both supports now only consume flask charges if their desired amount can be fully fulfilled.

#### Updated Patch Notes
* Added a new Mountain Splitter Ascendancy Passive Skill which grants Every Third Slam Skill that doesn't create Fissures which you use yourself causes 3 additional Aftershocks ahead and to each side of the initial area. Requires Crushing Impacts.
* Queen of the Forest now Increases Movement Speed by 25%, plus 1% per 600 Evasion Rating, up to a maximum of 75%. Other Modifiers to Movement Speed except for Sprinting do not apply (previously did not have the constant 25%, was and uncapped, was per 800, and Sprinting was not an exception) 800) This change does not affect existing items other than to apply the cap and the constant 25% increase, but the per Evasion rating value, which value will not be changed on existing items. This value can be updated using a Divine Orb.
* Ironhead Spear now deals 9-12 damage (from 7-13).
* Steelhead Spear now deals 33-44 damage (from 27-50).
* War Spear now deals 16-27 damage (from 14-26).
* Flying Spear now deals 46-77 damage (from 41-76).
* Forked Spear now has 1.55 Attacks per second (previously 1.6), and now deals 13-38 damage (previously 17-32).
* Branched Spear now has 1.55 Attacks per second (previously 1.6), and now deals 23-69 damage (previously 31-58).
* Pronged Spear now has 1.55 Attacks per second (previously 1.6), and now deals 30-89 damage (previously 40-75).
* Barbed Spear, Jagged Spear and Spiked Spear now have 1.5 attacks per second (previously 1.6), 6% base critical hit chance (previously 6.5%) and have gained the implicit "Bleeding you inflict deals damage 10-20% faster". Existing items will not have this implicit.
* Broad Spear now has 1.4 attacks per second (previously 1.5), and now deals 32-48 damage (previously 26-48). It now gained the implicit "25% increased melee strike range with this weapon". Existing items will not have this.
* Grand Spear now has 1.4 attacks per second (previously 1.5), and now deals 56-85 damage (previously 46-85). It now gained the implicit "25% increased melee strike range with this weapon". Existing items will not have this.
* Crossblade Spear now has 1.6 attacks per second (previously 1.55), now deals 25-52 damage (previously 28-51) and now has the Implicit "Prevent +3-7% of damage previously deflected hits". Existing items will not have this implicit.
* Seaglass Spear now has 1.6 attacks per second (previously 1.5) and now deals 29-53 damage (previously 31-57).
* Akoyan Spear now has 1.6 attacks per second (previously 1.5) and now deals 39-72 damage (previously 43-80).
{{Blockquote bottom}}

{{Blockquote top}}
### Updates for 9-12-2025
#### New Patch Notes
##### Player changes
* You now lose 5 rage per second if you have not taken damage or gained rage in the past 4 seconds (from 10 rage per second if not taken damage or gained rage in the past 2 seconds).

##### Support gem changes
* page=Spark (Earthbound) granted by the Earthbound Unique Voltaic staff is no longer mistakenly supportable by cooldown supports.
* Ancestral Cry is no longer mistakenly supportable by cooldown supports.
* Plague Burst, from Bursting Plague, is now supportable by cooldown supports.
* Ember Fusillade granted by Dusk Vigil Unique Ashen Staff is no longer mistakenly supportable by cooldown supports.
* Quill Burst is now supportable by cooldown supports.
* Armour Explosion is now supportable by cooldown supports.
* Volcanic Eruption is now supportable by cooldown supports.
* Brambles, from Brambleslam, is now supportable by cooldown supports.

##### Skill gem changes
* Iron Ward: Nova radius is now 6m (previously 1.8). Now Stores 160%-480% of mitigated Physical Damage (previously 65-145%).

##### Unique changes
* The Lethal Draw now has "Bow Attacks Consume 10% Of Your Maximum Life Flask Charges if Possible To Deal Added Physical Damage Equal to 5-10% Of Flask's Life Recovery Amount" (previously 5% of Flask's Life Recovery Amount). Existing items can be updated using a Divine Orb.
* The Hateforge Unique now has "300-400% increased Armour" (previously 50-80%), existing items can be updated using a Divine Orb. Now has Gain a random charge on reaching maximum Rage, no more than once every 3-6 seconds (previously 1-3 charges). It now also rolls "Gain 3-6 Rage on Hit", this change does not affect existing versions of the item.

##### Item changes
* Rabbit Idol now grants 5% increased Rarity of Items found (from 8%).
* The Lesser Essence of Haste now adds (8-10)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Essence of Haste now adds (11-13)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Greater Essence of Haste now adds (14-16)% increased Attack Speed to Bows and Crossbows, this is unchanged on Melee Weapons. Existing Items will not be affected by this change.
* The Perfect Essence of Sorcery now cannot be applied to Foci. (Now only Wands and Staves).

##### Endgame changes
* The Arbiter of Ash will now phase transition at a lower life threshold and will heal to full during the transition.

##### Monster changes
* Adjusted the following monsters (and subsequently their spectre variant):
* Frost Wraith: Lowered Spectre Cost, Reduced Cooldown of some skills.
* Lightning Wraith: Lowered Spectre Cost.
* Vile Vulture: Improved Monster AI, Lowered Spectre Cost.
* Faridun Impaler: Improved Monster AI, Lowered Spectre Cost.
* Bramble Hulk: Improved Monster AI, Reduced Cooldown of some skills.
* Skeletal Reaper: Improved Monster AI, Rebalanced monster power resulting in a lower Spectre Cost.
* Cultist Archer: Improved Monster AI, Reduced Cooldown of some skills.
* Blackstrider: Rebalanced monster power resulting in a lower Spectre Cost, Improved Monster AI, Increased the Web Mortar skill damage, Reduced Cooldown of some skills.
* Mud Simulacrum: Slam damage is now more consistant, Reduced Cooldown of some skills.
* Werewolf Prowler: Slightly increased attack damage.
* Ancient Ezomyte: Adjusted the Lightning Arrow skill to correctly be Attack damage.
* Brimstone Crab: Reduced Cooldown of some skills.
* Mar Acolyte: Improved Monster AI, Reduced Cooldown of some skills.
* Quadrilla: Improved Monster AI.
* Iron Sharpshooter: Improved Monster AI, Reduced Cooldown of some skills.
* Iron Thaumaturgist: Improved Monster AI, Reduced Cooldown of some skills.
* Fungal Proliferator: Improved Monster AI, Reduced Cooldown of some skills.
* Vaal Guard's which throw Oil and Explosive Grenades now have an 11 second Cooldown on their Oil Grenade (previously 2 seconds).

##### Bug fixes
* Fixed an issue where in some cases Explosive Shot would remove Fully Broken Armour from enemies.

#### Updated Patch Notes
* Escape Shot: Now fires 7 Ice Fragment Projectiles (previously 4), fires additional Ice Fragments as it levels up (11 at Level 20) and now deals 60-265% of Attack Damage (previously 55-172%). Ice Fragments now have an Explosion radius of 2 metres (previously 1.5 metres). Now has equal Magnitude of Chill inflicted as Freeze Buildup.
* Ice-Tipped Arrows: The Cooldown on Ice Fragments is now 150ms (from 300ms), Now Fires 5 Ice Fragments per Empowered Attack (from 3), and now deals 85-187% of Attack Damage (previously 64-131%). Now has a duration of 20 seconds (previously 8). Ice Fragments Explosion radius is now 1.8 metres (from 1.3). Empowered Attacks also gain 100% of Physical Damage converted to Cold Damage.
* Rhoa Mount: No longer increases your Movement Speed. Now has 100% reduced Movement Speed penalty from using Skills while mounted (previously 80%). Now reserves 100 spirit (previously 60).
{{Blockquote bottom}}

{{Blockquote top}}
### Updates for 11-12-2025
#### New Patch Notes
##### Player Changes
* Totem Placement speed now also scales the speed at which Totems emerge.

##### Passive Tree Changes
* Curse Area passive skills on the Passive Tree have been halved, now granting 10% Curse Area of Effect (previously 20%). The Zone of Control Notable skill now grants 20% increased Curse Area of Effect (previously 40%) but also grants 10% increased Curse Magnitudes (previously 8%). The Curse Area small passives on the Lich and Abyssal Lich now grant 15% increased Curse Area (previously 25%).

##### Support Changes
* Added the missing Chaos tag to extraction support.
* Second Wind I can no longer support Meta skills.
* Second Wind II can no longer support Meta skills.
* Second Wind III now has Restore 1% of maximum Life on use per one second cooldown of Supported Skills (previously 2%). Can no longer support Meta skills.

##### Skill Changes
* Temporal Chains, Elemental Weakness, Enfeeble, Vulnerability, Despair and Inevitable Agony now have lowered radius scaling for Gem Level 20+, increasing by 0.1 metres every 3 levels (previously every level).
* These changes are accompanied by a rework to Doedre's Undoing by changing it from scaling off Intellgence to instead scale based on the Supported Curses Level. This opens up the build without having to be Intelligence stacking.
* Firestorm: Now deals 31 to 47 Fire Damage at Gem level 11 (previously 16 to 23), scaling to 111 to 167 Fire Damage at Gem level 20 (previously 56 to 83). Storm radius is now 3 metres (previously 2.8. Now additionally has Fire Infusion grants 100% increased Damage. Fire Infusion now grants +1.5 metres to storm radius (previously 1.8). Fire Infusion now grants 100% increased bolt frequency (previously 200%). Cold infused Ice Bolts now deal 27 to 40 Cold Damage at Gem level 11 (previously 16 to 24), scaling to 95 to 143 Cold Damage at Gem level 20 (previously 58 to 86). Lightning Infused Lightning Bolts now deal 4 to 83 Lightning Damage at Gem level 11 (previously 2 to 44), scaling to 16 to 302 Lightning Damage at Gem level 20 (previously 8 to 156).
* Mirage Archer: Creating a Mirage now has a 10 second cooldown, the cooldown starts when a Mirage is created and is no longer reset by dodge rolling. You can now have multiple Mirages active at once. Mirage duration is now 5.4-6 seconds at gem levels 8-20 (previously 4.4-5).
* Mortar Cannon adjusted attack animation to begin later after summoning the cannon.
* Oil Grenade: Now deals 193-408% of Attack Damage (previously 77-163%). Oil Ground now has Once Ignited, Oil Ground adds 150% of this Attack's Fire Damage as unscalable Damage to the Ignite. Oil now Slows enemy movement speed by 40% (previously 20%).

##### Item Changes
* Curse Area of Effect Mods on Jewels have been reduced. Regular Jewels now grant 8-12% Curse Area of Effect (previously 15-25%) and Timeless Jewels now grant 3-6% (previously 6-12%).

##### Unique Item Changes
* Sands of Silk page=Blink (Sands of Silk) skill now has 3 Cooldown Uses (previously 1).
* Prism Guardian now has "1% increased Spirit Reservation Efficiency of Buff Skills per 100 Maximum Life" instead of "+1 to Maximum Spirit per 25 Maximum Life". Prism Guardian now has "+50 to Spirit". These changes do not affect existing items.

##### Bug Fixes
* Fixed a bug where fire infusion stats were not applying to Ice and Lightning Bolts of Firestorm.
* Fixed several bugs allowing stats affecting charge gain to effectively double dip. Chances to gain additional charges now only rolls before effects that change the type of change gained (such as Resonance keystone) - previously could roll twice, once before and once after. Similarly, both the above effects are only checked before effects that cause other things to gain your charges for you (such as Conduit keystone). This means only the original charge generator's stats affect the type and number of charges they give out in this way.
* Fixed a bug where Vaulting Impact and Thunderous Leap could not be animation cancelled.

#### Updated Patch Notes
* Ice Nova: Cold-Infused Ice Nova explosion and Chilled Ground radius are now 4.8 metres (previously 3.2). Cold-Infused Ice Nova now Deals 15 to 22 Cold Damage at Gem level 1-20 (previously 13-20), scaling to 448 to 672 Cold Damage at Gem level 20 (previously 394 to 591).
* Raise Zombie: Creating a Zombie from a Power Charge now also creates 2 additional non-empowered Zombies. Empowered Zombie now deals 122-253% more damage with Hits at Gem levels 5-20 (previously 100).
* Incinerate: Now additionally deals 11.1 Fire Damage per second at Gem level 1, scaling to 57.5 Fire Damage per second at Gem level 20. Ignited Ground duration is now 8 seconds (previously 4). Now has Ignites from a single use of this Skill Compound if not from Ignited Ground. Quality now grants 20% more Ignite duration (previously ignite magnitude). Now gains 7-2 milliseconds of fuel per Mana spent (previously 10-5). Now can store up to 5 seconds of fuel (previously 10 seconds). No longer has multiple maximum stages or deals 30% more damage per stage. No longer has 50% Less Ignite duration. No longer has Inflicts 80% less Flammability Magnitude. Now ignites as though dealing 16 to 24 Fire damage at Gem level 9 (previously 80-120), scaling to 83 to 124 Fire damage at Gem level 20 (previously 414-622). Incinerate Fuel can no longer be gained while using Incinerate. Incinerate ignites every 75ms, this will be described on the skill gem in a future patch shortly after 0.4.0.
* Ice Shot: Now converts 80% of Physical damage to Cold damage (previously 70%). Cone Angle increased by approximately 50%. Now has 25% more Freeze buildup. Now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 173-296%). Quality now grants 0-30% more Magnitude of Chill inflicted (previously 0-20% more Attack Damage). Shards now has fires 9-11 Projectiles (previously 6-8). Shards now deals 178-344% of Attack Damage at Gem levels 9-20 (previously 137-234%).
* Oil Grenade: Cooldown is now 4 seconds (previously 5). Oil and Oil ground duration is now 6 seconds (previously 5). Now deals 193-408% of Attack Damage (previously 77-163%). Oil Ground now has Once Ignited, Oil Ground adds 150% of this Attack's Fire Damage as unscalable Damage to the Ignite. Oil now Slows enemy movement speed by 40% (previously 20%).
{{Blockquote bottom}}

## Hotfixes
The following hotfixes were deployed after the 0.4.0 patch.

### Hotfix 1
These are the patch notes for hotfix 1.

{{Blockquote top}}
* Fixed a client crash that could occur in party play with a Druid.
* Fixed an instance crash.
{{Blockquote bottom}}

### Hotfix 2
These are the patch notes for hotfix 2.

{{Blockquote top}}
* Fixed a client crash in cosmetics panel while using a controller.
* Fixed a common client crash.
* Fixed an instance crash.
* Fixed an instance crash when using Unearth
* Fixed an issue where the game would not pause properly sometimes.
{{Blockquote bottom}}

### Hotfix 3
These are the patch notes for hotfix 3.

{{Blockquote top}}
* Fixed a bug where Cartographer's Chisels could drop 😳
* These items will be automatically removed soon.
{{Blockquote bottom}}

### Hotfix 4
These are the patch notes for hotfix 4.

{{Blockquote top}}
* Fixed another client crash in cosmetics panel while using a controller.
* Fixed a client crash in the Guild UI.
* Fixed a client crash.
* Fixed a bug where wolves from Pounce/Predator's Mark would deal no damage and be invincible after you die and revive
* Fixed 5 instance crashes.
* Fixed a client crash on Vulkan renderer.
* Fixed a bug where Raging Cry Support wasn't delaying Rage decay.
* Dying outside of boss encounters in the Atziri's Temple now allows you to respawn at the checkpoint instead of the Vaal Ruins.
* Thrashing Vines will now more consistently target & hit the same enemy repeatedly, improving its Single Target DPS.
* Any existing Cartographer's Chisel and Engineer's Orb will be deleted upon next login.
{{Blockquote bottom}}

### Hotfix 5
These are the patch notes for hotfix 5.

{{Blockquote top}}
* Reduced the damage of certain Monster burning ground skills as they were dealing incorrect damage, for example the burning ground from Uxmal, the Beast Lord
{{Blockquote bottom}}

### Hotfix 6
These are the patch notes for hotfix 6.

{{Blockquote top}}
* Boss Damage Reduction will now fall off faster
{{Blockquote bottom}}

### Hotfix 7
These are the patch notes for hotfix 7.

{{Blockquote top}}
* Lowered the ignite buildup and damage of the burning ground created from the map mod "Flaming"
{{Blockquote bottom}}

### Hotfix 8
These are the patch notes for hotfix 8.

{{Blockquote top}}
* Fixed the Stash always opening to a tab with Abyss Affinity set.
* Fixed 3 instance crashes.
{{Blockquote bottom}}

### Hotfix 9
These are the patch notes for hotfix 9.

{{Blockquote top}}
* Improved texture streaming for users with low available VRAM.
* Fixed 2 common client crashes.
* Fixed a client crash that could occur in the Fortress Map.
* Fixed a client crash that could occur with Ember Fussilade.
* Fixed a client crash that could occur in party play.
* Fixed a bug where reward rooms in the Temple were not Destabilising after completion.
{{Blockquote bottom}}

### Hotfix 10
These are the patch notes for hotfix 10.

{{Blockquote top}}
* Fixed a client crash caused by the chickens in Clearfell Encampment.
* Fixed a client crash on Vulkan renderer when resizing the window.
{{Blockquote bottom}}

## References
{{Reflist|refs=

}}
