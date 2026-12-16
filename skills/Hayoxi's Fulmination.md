# Hayoxi's Fulmination
source: https://www.poe2wiki.net/wiki/Hayoxi%27s_Fulmination
last_edit: 2026-06-29T01:23:45Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Chaos support gems, Cold support gems, Curse support gems, Fate of the Vaal, Fire support gems, Intelligence support gems, Lightning support gems, Lineage support gems, Physical support gems, Spell support gems, Trigger support gems

- name: Hayoxi's Fulmination
- drop_level: 65
- required_level: 65
- intelligence_percent: 100
- gem_tags: Support, Lineage, Spell, AoE, Trigger, Physical, Lightning, Cold, Fire, Chaos, Curse
- gem_tier: 0
- additional_skill_ids: SupportTriggeredAnnihilationPlayer
- support_gem_category: Cursed Ground
- flavour_text: The Architect of Destruction slipped explosive powder
under the royal temple one pinch at a time. For years,
he clung to that, never finding the courage to light it.
- gem_description: Supports Curse Skills. Supported Curse Skills create areas which Curse enemies so long as they are within them. Cursed areas from Supported Skills gather power before erupting in a column of annihilating light after a moderate delay.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Skills create Cursed Ground
Enemies on the Cursed Ground from a Supported Skill are Cursed while within it
Maximum 2 areas of Cursed Ground
Trigger Annihilation when Cursed Ground from Supported Skills have persisted for 7 seconds

Annihiliation
This Skill will copy the Level of the Gem it is Socketed in
Deals (25-#) to (37-#) Physical Damage
Impact radius is 1.7 metres
Hits a total of 6 times over 2 seconds
100% of Physical Damage Converted to other Damage Types matching the Supported Curse Gem's Tags
- level1: True
- drop_text: Drops from a Lineage Gems Vault (Hall of Reverence) in Atziri's Temple.
- release_version: 0.4.0

Hayoxi's Fulmination is a lineage support gem.

__TOC__

## Skill functions and interactions
Trigger Annihilation when Cursed Ground from Supported Skills have persisted for 7 seconds: the 7 second delay cannot be modified and does not scale with skill speed, duration, or cooldown recovery. Annihiliation will convert 100% of its physical damage randomly to the corresponding damage types based on the curse it is linked to, as well as changing colour to match the curse:

* Enfeeble: No conversion
* Elemental Weakness: Fire, Cold, or Lightning
* Inevitable Agony: No conversion
* Temporal Chains: No conversion
* Vulnerability: No conversion
* Despair: Chaos

## Version history

- 0.5.0: Fixed a bug where the Hayoxi's Fulmination Lineage Support was able to support non-Curse Skills.

- 0.4.0: Introduced to the game.
