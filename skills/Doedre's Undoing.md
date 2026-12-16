# Doedre's Undoing
source: https://www.poe2wiki.net/wiki/Doedre%27s_Undoing
last_edit: 2026-12-09T16:15:21Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Chaos support gems, Curse support gems, Intelligence support gems, Lineage support gems, Spell support gems, Trigger support gems

{{Item
|rarity_id                               = normal
|name                                    = Doedre's Undoing
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|drop_level                              = 65
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemDoedresUndoing
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|required_level                          = 65
|intelligence_percent                    = 100
|gem_tags                                = Support, Lineage, Spell, AoE, Trigger, Chaos, Curse
|gem_tier                                = 0
|skill_id                                = SupportDoedresUndoingPlayer
|additional_skill_ids                    = TriggeredCurseZoneHazardExplosionPlayer
|support_gem_category                    = Cursed Ground
|flavour_text                            = "Let the meat show us the way. Hail the meat, praise the
meat. The meat is both debasement and divinity alike. The
meat shall lead us down the path to true enlightenment."
|gem_description                         = Supports Curse Skills. Supported Curse Skills create an area which Curses Enemies within it, and spawns Witchtoads in that area. Witchtoads leap at enemies that get close, and seek out Cursed enemies with higher aggression. Dark Consequences will be Triggered when they hit enemies with their leap, violently exploding the Witchtoad.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = curse_apply_as_curse_zone
|static_stat1_value                      = 1
|static_stat2_id                         = curse_zones_are_hazards
|static_stat2_value                      = 1
|static_stat3_id                         = maximum_curse_zones_allowed
|static_stat3_value                      = 2
|static_stat4_id                         = support_cursed_ground_trigger_curse_explosion_on_hazard_trigger_chance_%
|static_stat4_value                      = 100
|stat_text                               = {{c|gem|Support}}
Supported Skills create Cursed Ground
Enemies on the Cursed Ground from a Supported Skill are Cursed while within it
Each Cursed Ground area from Supported Skill spawns a Witchtoad every {{c|value|0.25}} seconds, up to a Limit of {{c|value|4}}
Limit {{c|value|2}} areas of Cursed Ground

{{c|gem|Dark Consequences}}
{{c|gemdesc|Explodes a Witchtoad to deal spell damage in an area.}}
{{c|gemproperty|Level:}} {{c|value|(1-20)
This Skill will copy the Level of the Gem it is Socketed in}}
 {{c|gemproperty|Cost: }} {{c|value|0 Mana}}
{{c|gemproperty|Cast Time: }} {{c|value|1.00 sec}}
{{c|gemproperty|Critical Hit Chance: }} {{c|value|7.00%}}
Deals {{c|value|(5-186)}} to {{c|value|(10-345)}} Chaos Damage
Explosion radius is{{c|value|1.6}} metres
This skill is Triggered when Witchtoads leap at enemies
|level1                                  = True
|is_drop_restricted                      = false
|release_version                         = 0.3.0
}}

Doedre's Undoing is a lineage support gem.

__TOC__

## Skill functions and interactions
The damage scales based on the Level of the socketed Curse Gem.
A level 20 curse skill will deal 186 - 345 Chaos damage.

By default, triggered Dark Consequences costs no mana, but mana costs can be added by effects such as Archmage, requiring those costs to be paid every time the skill triggers.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.5.0|
* Doedre's Undoing: No longer causes Cursed Ground created by Supported Skills to become Hazards. Now causes Cursed Ground created by Supported Skills to spawn Witchtoads on an interval which seek out enemies and explode, dealing Chaos damage.
}}
{{Version history table row|0.4.0|
* Doedre's Undoing now scales based on the Supported Curses Level, rather than Intelligence.
}}
{{Version history table row|0.3.0b|
* Doedre's Dark Design, triggered by the Doedre's Undoing Support, now deals Spell Damage instead of Secondary Damage.
* Added "Spell" gem tag. {{undocumented}}
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist}}

{{Navbox Skills}}
