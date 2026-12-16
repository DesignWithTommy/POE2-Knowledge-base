# Spectral Volley
source: https://www.poe2wiki.net/wiki/Spectral_Volley
last_edit: 2026-12-09T14:59:16Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Attack support gems, Base items, Dexterity support gems, Projectile support gems

{{Item
|rarity_id                               = normal
|name                                    = Spectral Volley
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemSpectralVolley
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|dexterity_percent                       = 100
|gem_tags                                = Support, Attack, Projectile
|gem_tier                                = 4
|skill_id                                = SupportSpectralVolleyPlayer
|support_gem_category                    = Spectral Volley
|gem_description                         = Supports Bow or Spear Projectile Attacks you use yourself. Supported Skills deal lower damage initially, but generate Spectral Projectiles, which deal more damage when they fire. Spectral Projectiles linger and will fire a short duration after no new Spectral Projectiles have been created. Cannot support Channelling Skills, Leaping skills, or skills which rain Projectiles from above.
|static_cost_multiplier                  = 120
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = support_spectral_arrows_delay_between_projectiles_ms
|static_stat1_value                      = 100
|static_stat2_id                         = skill_has_spectral_arrows
|static_stat2_value                      = 1
|static_stat3_id                         = support_spectral_arrows_base_duration_ms
|static_stat3_value                      = 3000
|static_stat4_id                         = support_spectral_arrows_damage_+%_final_with_non_spectral_projectiles
|static_stat4_value                      = -60
|static_stat5_id                         = support_spectral_arrows_damage_+%_final_with_spectral_projectiles
|static_stat5_value                      = 20
|static_stat6_id                         = support_spectral_arrows_maximum_spectral_arrows
|static_stat6_value                      = 5
|stat_text                               = Attacks with Supported Skills create a Spectral Projectile
Spectral Projectiles will fire if no Spectral Projectiles have been created in the last 3 seconds
Supported Skills deal 60% less Damage when not fired from Spectral Projectiles
Supported Skills deal 20% more Damage when fired from Spectral Projectiles
Maximum 5 Spectral Projectiles
|level1                                  = 1
|release_version                         = 0.2.0
}}

Spectral Volley is a support gem.

__TOC__

## Skill functions and interactions
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* No longer has Supported Skills deal 60% less Damage when not fired from Spectral Projectiles, and now has Supported Skills deal 20% less Damage when fired from Spectral Projectiles (previously 20% more).
}}
{{Version history table row|0.2.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
