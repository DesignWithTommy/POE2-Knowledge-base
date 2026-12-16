# Rite of Passage
source: https://www.poe2wiki.net/wiki/Rite_of_Passage
last_edit: 2026-12-10T12:35:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Derived items, Unique charms

{{Item
|rarity_id                               = unique
|name                                    = Rite of Passage
|class_id                                = UtilityFlask
|base_item                               = Golden Charm
|explicit1_text                               = Possessed by Spirit Of The  for (10–20) seconds on use
|explicit1_random_list                   = {{Item random list mods|where=mods.generation_type=3 AND mods.mod_groups HOLDS "CharmUniqueBonuses" AND mods.id LIKE "UniqueCharm%Possess%" AND mods.id NOT LIKE "UniqueCharmRandomPossess1"}}
|flavour_text                            = To become a warrior and a hunter, each young
Azmeri must prove themselves before the Spirit.
|drop_text                               = Drops from monsters possessed by an Azmeri spirit. The types of spirit(s) possessing the monster do not affect the variant of this item dropped.
|is_drop_restricted                      = true
|release_version                         = 0.2.0
}}

Rite of Passage is a unique Golden Charm.

## Mechanics
Possessed by Spirit Of : This modifier randomly rolls one of the non-Sacred Azmeri Spirits and grants its possession effects. (e.g. Spirit Of The Bear grants 20% Increased Maximum Life, 60% increased Stun Threshold, 60% increased Stun Buildup, 20% reduced damage taken, and also periodically summon a spiritual Bear that uses slam attacks.) The variant cannot be rerolled.

Note: multiple copies of Rite of Passage do not stack, even if they have different Spirit effects.

{{Item acquisition}}

3 copies of this unique can be reforged using the Forgemaster's Bench. The input items can have different Spirits, but the output will always result in an Owl variant.

## List of Azmeri Spirit modifiers
{{:Azmerian_wisp#Wisp_modifiers}}
|}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Spirit buffs granted by Rite of the Passage or from any other sources on the player have changed. Below are what each Spirit buff now provides:
** Spirit Of The Owl: Players possessed by the Spirit Of The Owl have 25% increased Energy Shield Recharge Rate, 30% increased Damage, and Gain 20% of Damage as Extra Cold Damage. Players will also periodically summon a spiritual Owl that conjures a Freezing and Chilling Cold tornado.
** Spirit Of The Serpent: Players possessed by the Spirit Of The Serpent have 20% of Damage as Extra Chaos Damage, 50% increased Magnitude of Poison you inflict, and 30% increased Damage. Players will also be accompanied by Spiritual Snakes that periodically strike enemies with Poisoning Chaos Damage.
** Spirit Of The Primate: Players possessed by the Spirit Of The Primate have 30% increased Minion Damage, +23% to Chaos Resistance, and +3% to Maximum Chaos Resistance. Players will also periodically summon a group of spiritual Primates.
** Spirit Of The Bear: Players possessed by the Spirit Of The Bear have 30% Increased Life Regeneration Rate, 60% increased Stun Threshold, 60% increased Stun Buildup, and 8% reduced damage taken. Players will also periodically summon a spiritual Bear that uses slam attacks dealing extra Stun Damage.
** Spirit Of The Boar: Players possessed by the Spirit Of The Boar Gain 20% of Damage as Extra Physical Damage, 50% increased Magnitude of Bleeding you inflict, and have 8% reduced damage taken. Players will also periodically summon spiritual Boars that explode, dealing Physical Damage and Aggravates Bleeding.
** Spirit Of The Ox: Players possessed by the Spirit Of The Ox have 50% reduced Slowing Potency of Debuffs on them, 60% increased Elemental Ailment Threshold and Armour, and 8% reduced damage taken. Players will also periodically summon a spiritual stampede of Oxen that tramples over enemies, and crushing them.
** Spirit Of The Wolf: Players possessed by the Spirit Of The Wolf have 10% increased Skill Speed, 5% increased Movement Speed and Break Armour equal to 10% of Hit Damage dealt. Players will also periodically summon a spiritual Wolf which uses a Maiming dash attack.
** Spirit Of The Stag: Players possessed by the Spirit Of The Stag have +3% to all Maximum Elemental Resistances, 10% increased Skill Speed, 5% increased Movement Speed and Gain 20% of Damage as Extra Lightning Damage. Players will also periodically summon a spiritual Stag that calls down Shocking Lightning bolts.
** Spirit Of The Cat: Players possessed by the Spirit Of The Cat have 60% increased Evasion Rating, 30% increased Critical Hit chance, 10% increased Skill Speed and 5% increased Movement Speed. Players will also periodically summon a ravaging flurry of spiritual Cats that deal heavy damage to low life enemies.
}}
{{Version history table row|0.2.0f|
* Fixed a bug where the Spirit Of The Bear Azmeri Spirit was targetable and could be damaged. Don't hurt the bear :(
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
