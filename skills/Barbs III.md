# Barbs III
source: https://www.poe2wiki.net/wiki/Barbs_III
last_edit: 2026-12-09T21:45:03Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Melee support gems, Strength support gems, Strike support gems

{{Item
|rarity_id                               = normal
|name                                    = Barbs III
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemBarbsThree
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, Melee, Strike
|gem_tier                                = 5
|skill_id                                = SupportBarbsPlayerThree
|support_gem_category                    = Barbs
|gem_description                         = Supports Melee Strike Skills. After you Retaliate with Thorns Damage, you also deal your Thorns damage twice to enemies you Hit with Supported Skills.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = deal_thorns_damage_twice_on_hit_for_X_hits_after_thorns_trigger
|static_stat1_value                      = 1
|stat_text                               = Deal your Thorns damage twice to the next enemy Hit by Supported Skills after you Retaliate with Thorns
|level1                                  = 1
|inventory_icon                          = Barbs I
|release_version                         = 0.3.0
|drop_enabled                            = false
|removal_version                         = 1.0.0
}}

Barbs III is a support gem.

__TOC__

## Skill functions and interactions
When you have any skill supported by Barbs III, you gain 1 stack of the Barbs buff any time you retaliate with Thorns. Retaliating again resets the stack to 1.

While you have the Barbs buff, each time you hit with the supported skill, you lose a stack of the Barbs buff and deal your twice thorns damage to the same target. This is a single thorns hit that always deals double damage, not two separate thorns hits.

Despite the Supported Skills deal your Thorns Damage wording, the skill itself does not deal the thorns damage, and none of the skill's properties apply to the thorns damage. The thorns damage is dealt by its own separate hit that just happens at the same time as the attack hit.

Dealing thorns damage with the Barbs buff is not "Retaliating with Thorns" as required to gain the Barbs buff. To retaliate with thorns, you must be hit by an enemy.

If you have multiple skills supported by Barbs, they track their stacks of the Barbs buff separately. The UI does not give any indication of which stack goes with which skill, however.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Can no longer be obtained.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
