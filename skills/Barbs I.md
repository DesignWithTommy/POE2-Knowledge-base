# Barbs I
source: https://www.poe2wiki.net/wiki/Barbs_I
last_edit: 2026-06-01T17:42:51Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Melee support gems, Strength support gems, Strike support gems

{{Item
|rarity_id                               = normal
|name                                    = Barbs I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemBarbs
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, Melee, Strike
|gem_tier                                = 3
|skill_id                                = SupportBarbsPlayer
|support_gem_category                    = Barbs
|gem_description                         = Supports Melee Strike Skills. After you Retaliate with Thorns Damage, you also deal your Thorns damage to enemies you Hit with Supported Skills.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = deal_thorns_damage_on_hit_for_X_hits_after_thorns_trigger
|static_stat1_value                      = 4
|stat_text                               = Deal your Thorns damage to the next 4 enemies Hit by Supported Skills after you Retaliate with Thorns
|level1                                  = 1
|release_version                         = 0.2.0
}}

Barbs I is a support gem.

__TOC__

## Skill functions and interactions
When you have any skill supported by Barbs I, you gain 4 stacks of the Barbs buff any time you retaliate with Thorns. Retaliating again resets the stack to 4.

While you have the Barbs buff, each time you hit with the supported skill, you lose a stack of the Barbs buff and deal your thorns damage to the same target.

Despite the Supported Skills deal your Thorns Damage wording, the skill itself does not deal the thorns damage, and none of the skill's properties apply to the thorns damage. The thorns damage is dealt by its own separate hit that just happens at the same time as the attack hit.

Dealing thorns damage with the Barbs buff is not "Retaliating with Thorns" as required to gain the Barbs buff. To retaliate with thorns, you must be hit by an enemy.

If you have multiple skills supported by Barbs, they track their stacks of the Barbs buff separately. The UI does not give any indication of which stack goes with which skill, however.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Barbs" renamed to "Barbs I"
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
