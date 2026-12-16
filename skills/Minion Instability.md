# Minion Instability
source: https://www.poe2wiki.net/wiki/Minion_Instability
last_edit: 2026-06-29T00:05:44Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles describing bugs, Articles needing updates, Articles with unsourced statements, Base items, Fire support gems, Intelligence support gems, Minion support gems

{{update|reason=This page was adapted from the Minion Instability Keystone page on poewiki. Mechanics may need to be re-tested to confirm interactions and mechanics listed here.}}
{{Item
|rarity_id                               = normal
|name                                    = Minion Instability
|class_id                                = Support Skill Gem
|size_x                                  = 1
|size_y                                  = 1
|tags                                    = support_gem, gem, default
|metadata_id                             = Metadata/Items/Gem/SupportGemMinionInstability
|help_text                               = Place into a Skill's Support Gem socket in the Skills Panel to apply its effects to that Skill. You cannot have multiple Support Gems of the same Category socketed within one Skill.
|intelligence_percent                    = 100
|gem_tags                                = Support, Minion, Fire
|gem_tier                                = 2
|skill_id                                = SupportMinionInstabilityPlayer
|support_gem_category                    = Minion Instability
|gem_description                         = Supports skills which create Minions, causing them to violently explode when reduced to Low Life.
|static_cost_multiplier                  = 100
|static_damage_multiplier                = 100
|static_attack_speed_multiplier          = 100
|static_stat1_id                         = explode_on_low_life_%_maximum_life_to_deal
|static_stat1_value                      = 15
|stat_text                               = Minions from Supported Skills explode when reduced to Low Life, dealing 15% of their maximum Life as Fire Damage to surrounding Enemies
|level1                                  = 1
|release_version                         = 0.1.0
}}

Minion Instability is a support gem.

__TOC__

## Mechanics and Interactions
The explosion is an area hit from the minion, dealing secondary damage. Its base critical hit chance is 0%.

Minions summoned from the Supported Skill must be reduced to Low Life to explode. Anything that causes a minion to die without ever having low life (e.g. dying in 1 hit, replacement, expiring duration) will not cause an explosion. Minions summoned from supported skills that are set to low life when spawned will explode instantly.

Minion Instability does not scale with the Gain X% of Damage as Y modifier. Nodes such as Seething Body do not increase the explosion damage of Minion Instability.{{Bug}}{{Citation needed}}

*Fire Exposure: Ignites inflicted by Minion Instability explosions benefit from Fire Exposure support when they're socketed in the same gem.
*Fiery Death: Ignites inflicted by Minion Instability explosions do not benefit from Fiery Death support.{{Bug}}{{Citation needed}}

## Modifiers
Minions do not have the player's global stats; player stats have to be specific for minions or allies to directly affect the explosion. Stats from Auras, Sceptres, and Presence modifiers will continue to apply to nearby minions as they explode.

Because support gems affect all minions summoned from that minion skill, this support can be modified by other support gems despite itself not being a skill. The additional support gems need to be compatible with the supported minion skill, and said support gem's stats need to be compatible with the explosion's damage.

Note:Lightning Attunement and Cold Attunement will reduce the fire damage of the explosion and Brutality I will cause it to deal no fire damage entirely.

## Lowering Minion Life
It's possible to make minions reach low life in the following ways:
* letting them lose enough health during normal gameplay to get to under 35% life
* adding Infernal Legion I alongside this support gem to the desired minion skill.
* using a different skill supported by Minion Pact I or Minion Pact II depending on how much life the player and the minions have.
{{Item acquisition}}

## Version history
{{Version history table header}}
{{Version history table row|0.5.0|
* Fixed a bug where Minion Instability did not bypass Last Gasp.
}}
{{Version history table row|0.3.1b|
* Fixed a bug where Minion Instability was able to trigger on Spectres that had been removed after weapon swapping.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
