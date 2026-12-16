# Fairgraves' Curse
source: https://www.poe2wiki.net/wiki/Fairgraves%27_Curse
last_edit: 2026-12-12T06:09:51Z
categories: Articles describing bugs, Pages with broken item links, Pages with script errors, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Fairgraves' Curse
|class_id                                = Bow
|base_item                               = Artillery Bow
|inherent_skill1_id                      = PhantasmalArrowPlayer
|inherent_skill1_min_level               = 12
|explicit1                               = Adds (76-98) to (126-193) Fire Damage
|explicit2                               = (30-50)% increased Flammability Magnitude
|explicit3                               = (10-20)% increased Ignite Magnitude
|explicit4                               = 30% reduced Life Recovery rate
|explicit5                               = -30 Physical Damage taken from Hits
|explicit6                               = Attack Hits inflict Spectral Fire for 8 seconds
|explicit7                               = GhostfuseArrowUnique_1
|flavour_text                            = The power of the Allflame rends
souls just as easily as flesh.
|release_version                         = 0.3.0
}}
{{keyword infobox|SpectralFire}}

Fairgraves' Curse is a unique Artillery Bow. The required level depends on the level of granted skill.

## Mechanics
Phantasmal Arrow: Fires an arrow that embeds where it lands for a short duration before exploding, dealing damage with a high chance to ignite. Igniting any enemy this way will also apply Ignite to all enemies in the area.

Spectral Fire: Applies a debuff that causes affected targets to not take damage from ignite. Instead, the damage the ignite would have dealt accumulates, and when the debuff expires or the target dies, it causes an explosion that deals the accumulated damage to all enemies within 1.8 metres, including the affected target.
* The post-mitigation fire damage that would be dealt by the ignite is tracked. The total amount of damage stored is displayed on the buff icon.
* The explosion caused by Spectral Fire expiring can ignite, and while the damage of the explosion cannot be scaled, the ignite it inflicts can be, which potentially allows applying a larger magnitude ignite than the ignite prevented during the buff.
* Ignites that don't deal fire damage, such as those created by a character wearing Blackflame, are incompatible with spectral fire{{bug}} - their damage will be prevented but will not contribute damage to the explosion.

{{Item acquisition}}

## Gallery
## Legacy variants
Fairgraves' Curse has legacy variant.

{{legacy variant table header}}
{{legacy variant table row|1.0.0|
|implicit=
* Grants Skill: Level (12-20) Phantasmal Arrow
* 50% reduced Projectile Range
|explicit=
* Adds (76-98) to (126-193) Fire Damage
* (30-50)% increased Flammability Magnitude
* (10-20)% increased Ignite Magnitude
* 30% reduced Life Recovery rate
* -30 Physical Damage taken from Hits
* Attack Hits inflict Spectral Fire for 8 seconds
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now has 200-300% increased Flammability Magnitude (previously 30-50%).
* Now has 75-100% increased Ignite Magnitude (previously 10-20%).
* The Implicit Modifier on Artillery Bow and Obliterator Bow is now Bow Rain Skills fire 50% increased number of Projectiles. This does not affect existing items.
}}
{{Version history table row|0.4.0d|
* Spectral Fire now uses the player's stats for calculating its area of effect and dealing damage.
* Updated the Spectral Fire keyword to correctly state that damage modifiers do not scale the explosion further, this is purely a description change.
}}
{{Version history table row|0.3.0c|
* The Fairgraves' Curse Unique Bow can once again be obtained.
* Items with Required Level 46 now require Level 45 instead, and their requirements and stats have been adjusted. Required Dexterity reduced to 80 (from 82) and Physical Damage reduced to 39-72 (down from 40-74). This change applies to existing items. {{Undocumented}}
** Fairgraves' Curse still requires Level 46, however. {{Undocumented}}
}}
{{Version history table row|0.3.0|
* Introduced to the game.
* (Hotfix 8) Temporarily disabled the Unique Item Fairgraves' Curse from dropping until we can fix a client crash caused by it.
}}
{{Version history table end}}

{{Navbox Unique Items}}
