# Combo Finisher I
source: https://www.poe2wiki.net/wiki/Combo_Finisher_I
last_edit: 2026-12-09T14:23:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Conditional support gems, Dexterity support gems, Melee support gems, Strike support gems

{{Item
|rarity_id                               = normal
|name                                    = Combo Finisher I
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemComboFinisher
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Melee, Strike, Conditional
|gem_tier                                = 1
|skill_id                                = SupportComboFinisherPlayer
|support_gem_category                    = Combo Finisher
|gem_description                         = Supports Melee Attacks you use yourself. Supported Skills cannot be used until enough Combo has been built up, but deal more damage. Cannot support skills which already Combo.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = base_combo_stacks_decay_delay_ms
|static_stat1_value                      = 4000
|static_stat2_id                         = support_combo_finisher_damage_+%_final
|static_stat2_value                      = 25
|static_stat3_id                         = support_combo_finisher_required_number_of_combo_stacks
|static_stat3_value                      = 3
|stat_text                               = Supported Skills lose Combo if they
generate no Combo for 4 seconds
Supported Skills deal 25% more Damage
Supported Skills require 3 Combo to use
|level1                                  = 1
|release_version                         = 0.1.0
}}

Combo Finisher I is a support gem.

__TOC__

## Skill functions and interactions
When used to activate a channeling skill such as Resonating Shield, the more damage multiplier snapshots for the entire duration of the skill.

{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Supported Skills lose Combo if they generate no Combo for 6 seconds (previously 4), Supported Skills deal 40% More Damage (previously 25%), and Supported Skills Require 6 Combo to use (previously 3).
}}
{{Version history table row|0.3.0|
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* "Combo Finisher" renamed to "Combo Finisher I"
}}
{{Version history table row|0.2.0|
* Combo Finisher now causes Supported Skills to lose Combo if you generate no Combo for 4 seconds (previously 8).
* Added "Melee" and "Conditional" gem tags.{{undocumented}}
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
