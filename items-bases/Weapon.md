# Weapon
source: https://www.poe2wiki.net/wiki/Weapon
last_edit: 2026-12-15T02:17:40Z
categories: Weapons

Weapons are a category of equipment that are equipped to deal damage with attacks or provide various modifiers that modify a character's damage.

__TOC__

## Weapon sets
Characters can equip two one-handed weapons (dual wielding), a one-handed weapon and an off-hand, or a two-handed weapon. Weapons can only be equipped directly into the off-hand slot while dual wielding. Additionally, Bows can be equipped with a quiver.

Characters can equip two sets of weapons, and switch between them through a keybind for weapon swapping. Each of your skills can be assigned one or both specific weapon sets; if a skill is assigned to the opposite weapon set only, weapon set is swapped automatically when using that skill. It is possible to lock one weapon to be used on both sets.

## Martial weapons
{{keyword infobox|MartialWeapon}}
Martial weapons are used to perform attack skills. Martial weapons have base physical damage or elemental damage, critical hit chance, and attack time. These can be directly modified with local modifiers. Additionally, each melee weapon item class has an innate weapon range, which determines the distance from which they can physically strike enemies.

### Weapon range
Martial weapons have the following base ranges:
{{#cargo_query:
|tables = items, weapons
|join on = items._pageID=weapons._pageID
|fields = items.class=Item class, weapons.weapon_range=Range
|where = items.rarity_id = "normal"
  AND weapons.weapon_range IS NOT NULL
  AND items._pageNamespace = 0
  AND items.class_id != "Claw"
|group by = items.class
|order by = weapons.weapon_range, items.class_id
}}

## Caster weapons
{{Keyword infobox|CasterWeapon}}
Caster weapons are weapons that give bonuses to spells or minions and are not used to attack with. All caster weapons come with an inherent skill. They also have different pools of modifiers that suit their archetypes.

Wands, staves, and sceptres are caster weapons.

Sceptres have the distinction of being able to be wielded in either the main hand or off hand slot. It is not possible to dual wield sceptres.

## Summary
{| class="wikitable sortable"
! Weapon class !! H !! Type !! Dual Wield !! Off-hand !! Strength !! Dexterity !! Intelligence
|-
| Maces || 1/2 || Martial || {{yes}} || Mace, Shield, Foci, Sceptre || 100% || 0% || 0% 
|-
| Axes || 1/2 || Martial || {{yes}} || Axe, Shield, Foci, Sceptre || 75% || 25% || 0% 
|-
| Flails || 1 || Martial || {{no}} || Shield, Foci, Sceptre || 75% || 0% || 25% 
|-
| Swords || 1/2 || Martial || {{yes}} || Sword, Shield, Foci, Sceptre || 50% || 50% || 0% 
|-
| Crossbows || 2 || Martial || {{no}} || {{n/a}} || 50% || 50% || 0% 
|-
| Sceptres || 1 || Caster || {{no}} || Shield, Foci || 50% || 0% || 50%
|-
| Spears || 1 || Martial || {{no}} || Shield, Foci, Sceptre || 25% || 75% || 0% 
|-
| Bows || 2 || Martial || {{no}} || Quiver, Wanda || 0% || 100% || 0% 
|-
| Quarterstaves || 2 || Martial || {{no}} || {{n/a}} || 0% || 75% || 25%
|-
| Daggers || 1 || Martial || {{yes}} || Dagger, Shield, Foci, Sceptre || 0% || 50% || 50%
|-
| Traps || 2 || Trap || {{yes}} || {{n/a}} || 0% || 50% || 50%
|-
| Talismans || 2 || Martial || {{no}} || Sceptreb || 75% || 0% || 25%
|-
| Wands || 1 || Caster || {{no}} || Shield, Foci, Sceptre || 0% || 0% || 100%
|-
| Staves || 2 || Caster || {{no}} || Focic || 0% || 0% || 100%
|}

a Requires Arcane Archery

b Requires {{psl|Lord of the Wilds}}

c Requires {{psl|Instruments of Power}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Modifiers on Martial Weapons now roll up to +25% to Critical Damage Bonus (previously up to +39%). Existing items can be made worse with a Divine Orb.
* The Corruption Implicit on Martial Weapons is now +5-10% to Critical Damage Bonus (previously 10-15%). Existing items are unaffected by this change.
}}
{{Version history table row|0.2.0|
* The first two tiers of added Elemental Damage modifiers on Weapons have had their values lowered.
* Added Lighting Damage modifiers on Weapons have had their values slightly lowered.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## Trivia
Claws were originally planned to return as the main weapon of the Huntress, but was scrapped during development. Several unique claws from Path of Exile 1 have been added as unique gloves instead.

## References
{{reflist}}

{{Navbox Weapons}}

{{Sister|poewiki}}
