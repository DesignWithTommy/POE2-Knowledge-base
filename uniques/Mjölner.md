# Mjölner
source: https://www.poe2wiki.net/wiki/Mj%C3%B6lner
last_edit: 2026-12-12T05:10:58Z
categories: Pages with broken item links, Pages with script errors, Unique items with legacy variants

{{Item
|rarity_id                               = unique
|name                                    = Mjölner
|class_id                                = One Hand Mace
|base_item                               = Torment Club
|inherent_skill1_id                      = MetaCastLightningSpellOnHitPlayer
|inherent_skill1_min_level               = 16
|inherent_skill1_max_level               = 20
|explicit1                               = +200 Intelligence Requirement
|explicit2                               = +100 Strength Requirement
|explicit3                               = (250-350)% increased Physical Damage
|explicit4                               = (10-20)% increased Attack Speed
|explicit5                               = +(2-4) to Level of all Lightning Skills
|flavour_text                            = Look the storm in the eye and you will have its respect.
|release_version                         = 0.2.0
}}

Mjölner is a unique Torment Club.

## Mechanics
* {{sl|id=MetaCastLightningSpellOnHitPlayer}} is a meta skill that can be supported by any Lightning spell skill gem.
Like other items granting a skill, the required level scales depending on the level of the granted skill.

### List of skill gems Mjölner can trigger
{{Drop enabled gem table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Active Skill Gem"
   AND skill_gems.gem_tier > 0
   AND skill_gems.gem_tags HOLDS "Lightning" 
   AND skill_gems.gem_tags HOLDS "Spell"
   AND NOT (gem_description LIKE "%triggered%")
   AND NOT skill_gems.gem_tags HOLDS "Support"
   AND NOT skill_gems.gem_tags HOLDS "Aura"
   AND NOT skill_gems.gem_tags HOLDS "Herald"
   AND NOT skill_gems.gem_tags HOLDS "Channelling"
   AND NOT skill_gems.gem_tags HOLDS "Mine"
   AND NOT skill_gems.gem_tags HOLDS "Trap"
|orderBy=skill_gems.gem_tier
}}

{{Item acquisition}}

## Gallery
## Legacy variants
Mjölner has a legacy variant.

{{legacy variant table header}}
{{legacy variant table row|0.2.0h
|implicit=
* Grants Skill: Level (16-20) Thundergod's Wrath
|explicit=
* +200 Intelligence Requirement
* +100 Strength Requirement
* (150-200)% increased Physical Damage
* (10-20)% increased Attack Speed
* +1 to Level of all Lightning Skills
}}
{{Legacy variant table end}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The following base types now have a level requirement of 61 (previously 65): Blacksteel Tower Shield, Death Mask, Dueling Wand, Engraved Bracers, Exquisite Vest, Giant Maul, Havoc Raiment, Heavy Bow, Helix Spear, Heroic Armour, Magus Tiara, Ornate Gauntlets, Revered Vestments, Torment Club, Utility Wraps, and Wyrm Quarterstaff.
}}
{{Version history table row|0.3.0|
* Items with inherent Skills can now rarely drop with Skill levels up to level 20 in high-tier Maps.
}}
{{Version history table row|0.2.1|
* The Mjölner unique One Handed Mace now has 250–350% increased Physical Damage (previously 150–200%) and grants +2–4 to Level of Lightning Skills (previously +1). Existing items can be updated using a Divine Orb.
* The Lightning Spell on Melee Hit Meta Skill granted by Mjölner has been renamed to Thundergod's Wrath. It now causes Triggered Spells to cost no Mana and grants them a level-dependent amount of increased damage, up to 200% at Skill level 20.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Unique Items}}
{{sister|poewiki}}
