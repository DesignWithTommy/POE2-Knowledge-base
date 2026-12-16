# Last Gasp
source: https://www.poe2wiki.net/wiki/Last_Gasp
last_edit: 2026-10-15T23:27:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Base items, Duration support gems, Intelligence support gems, Minion support gems, Persistent support gems

- name: Last Gasp
- intelligence_percent: 100
- gem_tags: Support, Minion, Persistent, Duration
- gem_tier: 1
- support_gem_category: Last Gasp
- gem_description: Supports Skills that create Persistent Minions, causing those Minions to fight on when they are fatally wounded, dying after a short duration.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Minions from Supported Skills die 4 seconds after their Life is reduced to 0
- level1: 1
- release_version: 0.1.0

Last Gasp is a support gem.

__TOC__

## Skill functions and interactions
Once the minion has has their life reduced to 0, they do not die immediately and instead display a dark cloudy effect and cannot recover or regenerate life. They will die after 4 seconds have passed upon entering this state; this duration is fixed and does not appear to be modifiable with skill effect duration. They can die before the duration expires if they take damage exceeding their maximum life while in this state.

## Version history

- 0.5.0: Minions affected by Last Gasp Support or Tecrod's Revenge Lineage Support and Totems affected by the Unnamed Heartwood Oracle Notable Passive Skill can no longer die during the effect from taking further damage exceeding their Maximum Life.

- 0.3.0: Updated the description of Last Gasp Support to mention that supported minions die before the support's duration expires if they take damage exceeding their maximum life while fatally wounded. This functionality was already present but was previously not mentioned.

- 0.1.0: Introduced to the game.
