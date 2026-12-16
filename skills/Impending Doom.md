# Impending Doom
source: https://www.poe2wiki.net/wiki/Impending_Doom
last_edit: 2026-12-09T14:40:39Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Base items, Chaos support gems, Intelligence support gems, Spell support gems, Trigger support gems

{{about|the support gem|the Trial of Chaos modifier|The Trial of Chaos#List of Trial modifiers}}
{{Item
|rarity_id                               = normal
|name                                    = Impending Doom
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gems/SupportGemImpendingDoom
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Spell, AoE, Trigger, Chaos
|gem_tier                                = 1
|skill_id                                = ViciousHexSupportPlayer
|additional_skill_ids                    = DoomBlastPlayer
|support_gem_category                    = Impending Doom
|gem_description                         = Supports Curse skills you cast yourself, causing them to trigger Doom Blast on Cursed enemies when the Curse expires.
|static_cost_multiplier                  = 130
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = trigger_vicious_hex_explosion_when_curse_ends
|static_stat1_value                      = 1
|stat_text                               = {{c|gem|Support}}
Trigger Doom Blast when Curses from Supported Skills expire

{{c|gem|Doom Blast}}
{{c|gemproperty|Cooldown Time:}} {{c|value|0.15s (3 uses)}}
{{c|gemproperty|Cast Time:}} {{c|value|1.00s}}
{{c|gemproperty|Critical Hit Chance:}} {{c|value|7.00%}}
{{c|gemdesc|Deal Chaos damage in an area around the previously Cursed enemy.}}
Deals base Chaos Damage equal to 15% of your Current Mana
Blast radius is 2 metres
|level1                                  = True
|release_version                         = 0.1.0
}}

Impending Doom is a support gem. It triggers the spell Doom Blast when a supported curse expires.

Doom Blast deals Chaos damage in an area around the previously cursed enemy. 

__TOC__

## Skill functions and interactions
By combining a curse with Cursed Ground and either Spell Echo or Unleash, due to the limit of 1 Cursed Ground, the Cursed Ground will expire immediately, proccing Doom Blast.

Doom Blast does not have its own tooltip display, but does scale by increased spell damage and/or increased chaos damage.
See this thread for updates https://www.pathofexile.com/forum/view-thread/3768716 
 
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Now grants Trigger Doom Blast when targets Cursed by Supported Skills are killed, instead of Trigger Doom Blast when Curses from Supported Skills expire.
}}
{{Version history table row|0.2.0|
* Impending Doom's triggered Doom Blast now has a base Critical Hit Chance of 7% (previously 5%).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki=Impending Doom Support}}
