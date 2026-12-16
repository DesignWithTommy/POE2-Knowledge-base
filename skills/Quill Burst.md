# Quill Burst
source: https://www.poe2wiki.net/wiki/Quill_Burst
last_edit: 2026-12-09T16:34:18Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: AoE support gems, Attack support gems, Base items, Melee support gems, Physical support gems, Strength support gems, Trigger support gems

- name: Quill Burst
- strength_percent: 100
- gem_tags: Support, Attack, AoE, Melee, Trigger, Physical
- gem_tier: 3
- additional_skill_ids: TriggeredQuillburstPlayer
- support_gem_category: Quill Burst
- gem_description: Supports Melee Attack Skills. Supported Skills trigger Quill Burst, which deals your Thorns Damage in an Area around the target struck. Quill Burst can only be triggered on Hit after you've
Retaliated with Thorns Damage.
- static_cost_multiplier: 100
- static_damage_multiplier: 100
- static_attack_speed_multiplier: 100
- stat_text: Supported Skills trigger Quill Burst on their next 3 Hits after you Retaliate with Thorns
- level1: True
- release_version: 0.2.0

Quill Burst is a support gem.

__TOC__

## Skill functions and interactions
When you retaliate with thorns, you gain stacks of the Quill Burst buff. Then, when you hit a target with the supported skill, you lose a stack of the buff to trigger the Quill Burst skill, which deals your thorns damage to everything else in an area.

The triggered Quill Burst skill has a default radius of 1.5 meters, and a default cooldown of 0.15 seconds. It cannot hit the target it was triggered from.

Because the triggered Quill Burst is a skill internally, it is affected by things that do not ordinarily affect thorns. For example, it has the area of effect tag, so area modifiers apply to it. Moreover, other support gems linked together with Quill Burst may apply to Quill Burst, if compatible. Quill Burst is the only thorns-skill like this; other forms of thorns damage, including Barbs I et al., do not involve an actual skill being triggered, and so cannot be supported by support gems.

## Version history

- 1.0.0: Inherently Triggered Skills and Supports which had 0 Mana Cost now have no Cost. Previously this caused sources of added costs (Mana, Life cost, Rage) to apply to these Triggered Skills.

- 0.4.0: Quill Burst is now supportable by cooldown supports.

- 0.2.0: Introduced to the game.
