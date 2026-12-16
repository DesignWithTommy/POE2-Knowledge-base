# Mahuxotl's Machination
source: https://www.poe2wiki.net/wiki/Mahuxotl%27s_Machination
last_edit: 2026-05-22T15:36:04Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Items with improper modifiers, Trial of Chaos, Unique items with legacy variants, Unique shields, Vaal unique items

{{Item
|rarity_id                               = unique
|name                                    = Mahuxotl's Machination
|class_id                                = Shield
|base_item                               = Omen Crest Shield
|required_level                          = 48
|inherent_skill1_id                      = ShieldBlockPlayer
|inherent_skill1_min_level               = 0
|inherent_skill1_max_level               = 0
|explicit1                               = (333-666)% increased Armour and Energy Shield
|explicit2                               = (66-333)% increased effect of Socketed Soul Cores
|explicit3                               = Everlasting Sacrifice
|explicit4_text                               = Has 2 Augment Sockets (Hidden)
|flavour_text                            = The Banished Architect sought to employ the darkest secrets of the Vaal.
|drop_text                               = Drops from The Trialmaster.
|is_drop_restricted                      = true
|release_version                         = 0.1.0
}}
{{Keyword infobox|EverlastingSacrifice}}
Mahuxotl's Machination is a unique Omen Crest Shield.

## Mechanics
{{main|Soul core}}

The Everlasting Sacrifice modifier grants the effects of Everlasting Sacrifice, a keystone that does not exist on the passive skill tree. Mahuxotl's Machination is the only way to obtain the effects of this keystone. This effect grants the following: When you reach full Energy Shield, Sacrifice all Energy Shield to gain +5% to all Maximum Resistances for 4 seconds.

### List of compatible soul cores
{{Drop enabled base item table
|where = items.class_id = "SoulCore"
  AND augments.type_id = "SoulCore"
  AND (augments.stat_text LIKE "%Armour:%" OR augments.stat_text LIKE "%Shields:%")
|drop_level=1
|augment_stats=1
}}

{{Vaal unique}}

{| class="wikitable sortable"
! Vaal cultivation modifier
|-
| {{ml|UniqueMutatedVaalEnergyShieldDelay1}}
|-
| {{ml|UniqueMutatedVaalArmourAppliesToElementalDamage}}
|}

{{Item acquisition}}

## Legacy variants
Mahuxotl's Machination has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.4.0
|explicit=
* (333-666)% increased Armour and Energy Shield
* 100% increased effect of Socketed Soul Cores
}}
{{legacy variant table row|0.2.0
|explicit=
* (333-666)% increased Armour and Energy Shield
* (333-666)% increased effect of Socketed Soul Cores
}}
{{Legacy variant table end}}

## Gallery
## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Mahuxotl's Machination now has "66-333% Increased Effect of Socketed Soul Cores" (previously 100%). Existing versions of this item can be made better or worse with a Divine Orb, good luck!
}}
{{Version history table row|0.2.0|
* The Mahuxotl's Machination Unique Shield now has 100% increased Effect of Socketed Soul Cores (from 333-666%). Now has the additional property of "Everlasting Sacrifice".
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Trial of Chaos}}
{{Navbox Unique Items}}
{{sister|poewiki}}
