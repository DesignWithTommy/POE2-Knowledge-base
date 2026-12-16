# Grip of Kulemak
source: https://www.poe2wiki.net/wiki/Grip_of_Kulemak
last_edit: 2026-12-08T19:33:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Abyss, Derived items, Pages with broken skill links, Unique items with legacy variants, Unique rings

{{Item
|rarity_id                               = unique
|name                                    = Grip of Kulemak
|class_id                                = Ring
|base_item                               = Abyssal Signet
|explicit1                               = (30-20)% reduced Presence Area of Effect
|explicit2                               = (30-20)% reduced Light Radius
|explicit3_text                               =  (Hidden)
|explicit3_random_list                   = {{Item random list mods|where=mods.domain=1 AND mods.generation_type=3 AND mods.id LIKE "%PassageUnique%" 
AND mods.id NOT LIKE "%PassageUniqueAmanamuReducedMovementPenalty%"
AND mods.id NOT LIKE "%PassageUniqueKurgalAbyssalWastingAccuracyRatingPlusPercent%"
AND mods.id NOT LIKE "%PassageUniqueAmanamuFasterCursedActivation%"
AND mods.id NOT LIKE "%PassageUniqueAmanamuYouAndAllyCooldownPresence%"
AND mods.id NOT LIKE "%PassageUniqueKurgalMetaSkillsGenerateIncreasedEnergy%"
AND mods.id NOT LIKE "%PassageUniqueKurgalManaRegenWhileSurrounded%"
AND mods.id NOT LIKE "%PassageUniqueUlamanLifeRegenWhileSurrounded%"
AND mods.id NOT LIKE "%PassageUniqueKurgalTriggeredSkillsDealIncreasedDamage%"
AND mods.id NOT LIKE "%PassageUniqueUlamanYouAndAllyAccuracyRatingPercent%"
AND mods.id NOT LIKE "%PassageUniqueKurgalAbyssalWastingInstantManaLeechPercent%"
AND mods.id NOT LIKE "%PassageUniqueUlamanAbyssalWastingInstantLifeLeechPercent%"
}}
|flavour_text                            = Drink deeply of the Well.
Let the Abyss coil within.
|drop_text                               = Drops from Vessel of Kulemak.
|is_drop_restricted                      = true
|release_version                         = 0.3.0
}}

Grip of Kulemak is a unique Abyssal Signet.

## Mechanics
{{keyword infobox|AbyssalWasting}}
{{stl|Abyssal Wasting}}: Abyssal Wasting is a debuff that causes affected targets to have 50% reduced life regeneration. Certain modifiers on Grip of Kulemak can also add further effects. Increases to abyssal wasting magnitude modifies these effects as well. The debuff uses the skill icon of {{sl|Convalescence}}, though it is unrelated.

Grip of Kulemak has no Desecrated modifiers by default, but interacting with the petrified Liches during the Vessel of Kulemak encounter can add up to four custom Desecrated modifiers prior to it being dropped, rolling between three pools based on which Lich's empowerment was selected for the first three mods. The fourth mod will always be random between the three Liches.

The item's 2D art changes depending on the number of Desecrated modifiers added to it as pictured to the left, from 0-4.

Note that although during the Vessel of Kulemak encounter Grip of Kulemak will display as having unrevealed Desecrated modifiers, once it actually drops the Desecrated modifiers will be converted into regular custom modifiers, and the item will no longer have the  Desecrated item icon in its name plate as it is no longer considered Desecrated. This item cannot be revealed at the Well of Souls.

Using the Forgemaster's Bench to 3-to-1 this item will always result in it having no custom modifiers.

{{clear}}
{{Item acquisition}}

## List of custom Desecrated modifiers
The following mods can appear on the ring depending on the Lich chosen. The modifiers are not divided into prefix and suffix modifiers, therefore they cannot be deterministically chosen.  Players can only select a Lich and hope to get any mod from that Lich's mod pool.

Notably, the modifier You and Allies in your Presence have (7-12)% increased Attack Speed exists both by itself and as a hybrid modifier alongside Onslaught for 4 seconds when a Minion Dies; these modifiers stack.

{{Grip of Kulemak modifiers}}

{{Modifier table
|q_tables = mod_stats, mod_spawn_weights
|q_join = mods._pageID=mod_stats._pageID, mods._pageID=mod_spawn_weights._pageID
|q_where=mods.domain=1 AND mods.generation_type=3 AND mods.id LIKE "%PassageUnique%" 
AND mods.id NOT LIKE "%PassageUniqueAmanamuReducedMovementPenalty%" 
AND mods.id NOT LIKE "%PassageUniqueAmanamuReducedMovementPenalty%"
AND mods.id NOT LIKE "%PassageUniqueKurgalAbyssalWastingAccuracyRatingPlusPercent%"
AND mods.id NOT LIKE "%PassageUniqueAmanamuFasterCursedActivation%"
AND mods.id NOT LIKE "%PassageUniqueAmanamuYouAndAllyCooldownPresence%"
AND mods.id NOT LIKE "%PassageUniqueKurgalMetaSkillsGenerateIncreasedEnergy%"
AND mods.id NOT LIKE "%PassageUniqueKurgalManaRegenWhileSurrounded%"
AND mods.id NOT LIKE "%PassageUniqueUlamanLifeRegenWhileSurrounded%"
AND mods.id NOT LIKE "%PassageUniqueKurgalTriggeredSkillsDealIncreasedDamage%"
AND mods.id NOT LIKE "%PassageUniqueUlamanYouAndAllyAccuracyRatingPercent%"
AND mods.id NOT LIKE "%PassageUniqueKurgalAbyssalWastingInstantManaLeechPercent%"
AND mods.id NOT LIKE "%PassageUniqueUlamanAbyssalWastingInstantLifeLeechPercent%"
|orderBy = mods.id ASC
|stat_text=1
|name=1
|responsive=1
}}

## Legacy variants
Grip of Kulemak has legacy variants.

{{legacy variant table header}}
{{legacy variant table row|0.5.4
|explicit=
* (20-30)% reduced Presence Area of Effect
* (20-30)% reduced Light Radius
*  (Hidden)
Updated modifiers
* (40-60)% increased Magnitude of Abyssal Wasting you inflict
* (20-30)% increased chance to inflict Ailments against Enemies affected by Abyssal Wasting
* Abyssal Wasting also applies (-8--6)% to Fire Resistance 
* Abyssal Wasting also applies (-8--6)% to Cold Resistance 
* Abyssal Wasting also applies (-8--6)% to Lightning Resistance
* +(15-20) to Spirit while you have at least 200 Strength 
* +(15-20) to Spirit while you have at least 200 Intelligence 
* +(15-20) to Spirit while you have at least 200 Dexterity
* (15-25)% increased Ignite Magnitude 
* (15-25)% increased Magnitude of Chill you inflict 
* (15-25)% increased Magnitude of Shock you inflict
* 30% increased Thorns damage if you've consumed an Endurance Charge Recently
* (8-14)% increased Skill Effect Duration
* You and Allies in your Presence have (6-10)% increased Cooldown Recovery Rate
* (4-6)% increased Spirit Reservation Efficiency of Skills
* 1% increased Cast Speed per 20 Spirit
* Recover (2-3)% of your maximum Mana when an Enemy dies in your Presence
* Spell Skills have (7-15)% increased Area of Effect
* (7-15)% increased Area of Effect for Attacks
* (20-30)% increased Life Regeneration rate while Surrounded
Merged/updated modifiers
* Gain (5-10)% of Damage as Extra Fire Damage
* (4-6)% increased Strength 
* Gain (5-10)% of Damage as Extra Cold Damage
* (4-6)% increased Intelligence 
* Gain (5-10)% of Damage as Extra Lightning Damage
* (4-6)% increased Dexterity
* (20-30)% increased Armour 
* +(20-30)% of Armour also applies to Elemental Damage 
* (20-30)% increased maximum Energy Shield 
* (15-25)% faster start of Energy Shield Recharge 
* (20-30)% increased Evasion Rating
* Gain Deflection Rating equal to (8-16)% of Evasion Rating
* (5-10)% increased maximum Life
* Recover (2-3)% of your maximum Life when an Enemy dies in your Presence
* (5-10)% increased maximum Mana
* (6-12)% of Damage is taken from Mana before Life
* (20-10)% reduced Slowing Potency of Debuffs on You
* Debuffs you inflict have (12-20)% increased Slow Magnitude
* Projectiles have (40-50)% chance for an additional Projectile when Forking
* Projectiles have (10-16)% chance to Chain an additional time from terrain
* Gain Arcane Surge when a Minion Dies
* You and Allies in your Presence have (7-12)% increased Cast Speed
* Gain Onslaught for 4 seconds when a Minion Dies
* You and Allies in your Presence have (7-12)% increased Attack Speed
Legacy modifiers
* (20-30)% increased Accuracy Rating against Enemies affected by Abyssal Wasting
* (10-20)% faster Curse Activation
* You and Allies in your Presence have (10-14)% increased Cooldown Recovery Rate
* Meta Skills gain (10-16)% increased Energy
* Triggered Spells deal (25-40)% increased Spell Damage 
* (40-60)% increased Mana Regeneration Rate while Surrounded 
* (30-40)% increased Life Regeneration rate while Surrounded
* You and Allies in your Presence have (20-28)% increased Accuracy Rating
Removed modifiers
* (10-20)% of Mana Leeched from targets affected by Abyssal Wasting is Instant 
* (10-20)% of Life Leeched from targets affected by Abyssal Wasting is Instant
}}
{{legacy variant table row|0.4.0
|explicit=
* (20-30)% reduced Presence Area of Effect
* (20-30)% reduced Light Radius
*  (Hidden)
* (5-8)% reduced Movement Speed Penalty from using Skills while moving
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.3|
* Added 13 new Abyssal Wasting Modifiers for the Grip of Kulemak Unique Ring.
* Many of the Grip of Kulemak Desecrated Modifiers have been combined into a single Modifier, increased numerically, or disabled. Existing items can be updated using a Divine Orb to receive the new values, however new Modifiers will only generate on new versions of the item.
* (Hotfix 6) Fixed a bug where a modifier introduced in 0.5.3 for the Grip of Kulemak Unique Ring was not functioning correctly. It will no longer be invisible on new versions of the item, though existing items will need to be updated with a Divine Orb in order for the modifier to be displayed.
* Any items which had the modifiers (10-20)% of Mana Leeched from targets affected by Abyssal Wasting is Instant or (10-20)% of Life Leeched from targets affected by Abyssal Wasting is Instant had their modifiers changed to a different modifier. The result of this change is unknown.{{Undocumented}}
}}
{{Version history table row|0.5.0|
* Modifiers that applies to Allies in your Presence, such as those on Sceptres and the Grip of Kulemak Unique Ring, no longer stack in a party if multiple party members have Modifiers of the same type. This change does not affect the "Allies in your Presence deal 50% increased Damage" Modifier from the Leer Cast Unique Helmet.
* Fixed a bug where the upgraded variants of Grip of Kulemak could not be stored in the Unique Stash Tab.
}}
{{Version history table row|0.4.0|
* Grip of Kulemak can no longer roll reduced Movement Speed Penalty from using Skills while moving.
* Grip of Kulemak has had many of its modifier ranges buffed.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Unique Items}}
