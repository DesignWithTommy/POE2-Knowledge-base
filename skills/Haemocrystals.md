# Haemocrystals
source: https://www.poe2wiki.net/wiki/Haemocrystals
last_edit: 2026-12-09T16:25:37Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Newly released content, Physical support gems, Strength support gems, Trigger support gems

{{new content|0.2.0}}
{{Item
|rarity_id                               = normal
|name                                    = Haemocrystals
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemHaemocrystals
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|strength_percent                        = 100
|gem_tags                                = Support, Attack, AoE, Trigger, Physical
|gem_tier                                = 3
|skill_id                                = SupportHaemocrystalsPlayer
|additional_skill_ids                    = TriggeredHaemocrystalsPlayer
|support_gem_category                    = Haemocrystals
|gem_description                         = Supports Attack Skills you use yourself which can cause Damaging Hits. Supported Skills Consume Bleeding on Hit to create explosive blood-filled crystals, but cannot themselves inflict Bleeding. Cannot Support Skills which already Consume Bleeding.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = cannot_cause_bleeding
|static_stat1_value                      = 1
|static_stat2_id                         = consume_bleed_to_create_X_haemocrystals
|static_stat2_value                      = 4
|static_stat3_id                         = haemocrystals_X_additional_crystals_on_consuming_aggravated_bleed
|static_stat3_value                      = 2
|static_stat4_id                         = support_haemocrystals_maximum_allowed_crystals
|static_stat4_value                      = 20
|stat_text                               = Supported Attacks cannot cause Bleeding
Supported Skills Consume Bleeding on Enemies they Hit, creating 4 Haemocrystals
Supported Skills create 2 additional Haemocrystals when Consuming Aggravated Bleeding
Maximum 20 active Haemocrystals
|level1                                  = True
|release_version                         = 0.2.0
}}

Haemocrystals is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer causes Supported Skills to consume Bleeding, and Triggers the Skill which creates the crystals when hitting a bleeding enemy instead.
* Is now considered a Fragment Skill and triggered Haemocrystals now behave as a Fragment.
* Now have a base radius of 1.5 metres (previously 1.0).
* Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
