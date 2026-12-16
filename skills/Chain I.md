# Chain I
source: https://www.poe2wiki.net/wiki/Chain_I
last_edit: 2026-12-09T14:22:36Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Chaining support gems, Dexterity support gems, Projectile support gems

{{about|the support gem|the projectile behaviour|Chain}}
{{Item
|rarity_id                               = normal
|name                                    = Chain I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemChain
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Projectile, Chaining
|gem_tier                                = 1
|skill_id                                = SupportChainPlayer
|support_gem_category                    = Chain
|gem_description                         = Supports Projectile skills and any other skills that Chain, causing them to Chain additional times.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = number_of_chains
|static_stat1_value                      = 1
|static_stat2_id                         = support_chain_hit_damage_+%_final
|static_stat2_value                      = -30
|stat_text                               = Supported Skills Chain +1 times
Supported Skills deal 30% less Damage with Hits
|level1                                  = 1
|inventory_icon                          = Chain (support gem)
|release_version                         = 0.1.0
}}

Chain I is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Damage penalty now does not apply to the first hit, only the chains.
}}
{{Version history table row|0.4.0|
* Chain I Support no longer grants Supported Skills Chain 100% more times. Now grants Supported Skills deal 30% less Damage with Hits (previously 50%).
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Chain" renamed to "Chain I"
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Chain Support}}
