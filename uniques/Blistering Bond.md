# Blistering Bond
source: https://www.poe2wiki.net/wiki/Blistering_Bond
last_edit: 2026-08-30T05:55:52Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique items with legacy variants, Unique rings

{{Item
|rarity_id                               = unique
|name                                    = Blistering Bond
|class_id                                = Ring
|base_item                               = Ruby Ring
|explicit1                               = +(40-60) to maximum Life
|explicit2                               = +(20-30)% to Fire Resistance
|explicit3                               = -(15-10)% to Cold Resistance
|explicit4                               = You take Fire Damage instead of Physical Damage from Bleeding
|explicit5                               = Fire Damage also Contributes to Bleeding Magnitude
|explicit6                               = Bleeding you inflict deals Fire Damage instead of Physical Damage
|flavour_text                            = "The Brotherhood of Silence does not set out to torture our targets.
Excruciating pain is simply a byproduct of certain... necessary methods."
|release_version                         = 0.1.0
}}

Blistering Bond is a unique Ruby Ring.

## Mechanics
## Interactions
Bleeding you inflict deals Fire Damage instead of Physical Damage: This modifier causes enemies who are inflicited by bleeding from you to take the bleeding damage as fire damage instead of physical damage. Note that this is not conversion.  
* Offensively, bleeding is considered fire damage over time and will count as a Burn. The wearer's fire hit damage does not contribute to bleeding, unless they have a stat that allows physical/all damage contributes to bleeding magnitude (which the item does also provide). 
* Defensively, bleeding is mitigated as fire damage by the enemy's fire resistance and modifiers to fire damage taken.
** This means bleeding can no longer benefit from effects that lower enemy physical damage reduction. 
** This also means that enemies with sources of immunity to fire damage will be unaffected by bleeding. If a Blistering Bond bleeding is reflected to the player, the same principles apply.
* This effect also affects non-player bleeding from other sources such as minions, as long as the enemy has been inflicted with bleeding with an ongoing duration by the wearer, even if it is not the bleeding actively dealing damage.

{{Item acquisition}}

## Legacy variants
Blistering Bond has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.5.0
|implicit=
* +(20-30)% to Fire Resistance
|explicit=
* +(40-60) to maximum Life
* +(20-30)% to Fire Resistance
* -(15-10)% to Cold Resistance
* You take Fire Damage instead of Physical Damage from Bleeding
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.1|
* (Hotfix 5) Fixed a bug where the Blistering Bond unique ring's "Bleeding you inflict deals Fire Damage instead of Physical Damage" stat still checked whether you could inflict bleeding based on whether you were capable of dealing physical damage. It now checks whether you are capable of dealing fire damage.
}}
{{Version history table row|0.5.0|
* The Blistering Bond Unique Ring now has Fire Damage also Contributes to Bleeding Magnitude, and Bleeding you Inflict deals Fire damage instead of Physical damage, in addition to its other modifiers. Existing items are not affected by this change.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* Blackflame

## References
{{reflist|refs=

}}

{{Navbox Unique Items}}
