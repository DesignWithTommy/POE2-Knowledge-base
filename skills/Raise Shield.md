# Raise Shield
source: https://www.poe2wiki.net/wiki/Raise_Shield
last_edit: 2026-12-12T15:30:09Z
categories: AoE skill gems, Attack skill gems, Base items, Channelling skill gems, Item granted skills, Melee skill gems, Pages with broken item links, Physical skill gems

- name: Raise Shield
- gem_tags: Attack, AoE, Melee, Physical, Channelling
- gem_tier: 0
- gem_description: Raise your Shield to Block all incoming Blockable hits. Release immediately after Blocking when an enemy is close to perform a Shield Bash, damaging and Stunning enemies. While your Shield is raised you cannot be Light Stunned by hits you Block, but Blocking too much damage may Heavy Stun you. You cannot Evade while your Shield is raised, but Evasion instead grants an equal chance to avoid this Heavy Stun buildup.
- active_skill_name: Raise Shield
- item_class_id_restriction: Shield
- equipment_requirement: Armoured Shield
- cast_time: 1.0
- static_cost_types: Mana,ManaPerMinute
- static_cost_amounts: 0,0
- static_critical_strike_chance: 5
- static_damage_multiplier: 80
- static_attack_speed_multiplier: 100
- static_attack_time: 0.55
- stat_text: Shield Bash causes 600% more Heavy Stun buildup
Shield Bash always Light Stuns
Shield Bash Dazes if holding a Tower Shield
Shield Bash can't be Evaded
Shield Bash deals 3 to 4 Physical Damage per 5 Armour on Shield
- level1: 1
- level1_level_requirement: 0
- drop_text: Granted by Armoured Shields
- release_version: 0.1.0

Raise Shield is a channelling skill granted by tower shields and crest shields that causes the user to hold their shield in front of them to block incoming attacks. Releasing the skill shortly after blocking a hit will perform a Shield Bash that deals damage and stuns enemies.

## Skill functions and interactions
The user holds their shield in front while holding this skill to maintain an "Active Block" state. While channelling Raise Shield the character moves at 25% of their original speed. Active Block functions as a directional 100% chance to block strikes and projectiles in a cone from the direction the shield is raised towards. All effects related to block will trigger when blocked by Active Block.

Passive block chance still applies while using Raise Shield for any hits not blocked by Active Block. Raise Shield grants immunity to Light Stun while active.

### Player heavy stun
Blocking hits with Raise Shield builds up the Player Heavy Stun gauge. The amount the bar fills is relative to damage and stun value of the hits. If the bar is fully filled, the player is inflicted with a Heavy Stun. Increasing the stun threshold of the character will reduce the amount the bar fills during Active Block. After not actively blocking for 2 seconds, the Stun bar will begin to passively empty itself.

Hits you block with Active Block cannot be evaded, but they will still roll for Evasion. If successful, the blocked hit will not build up any Player Heavy Stun.

### Shield bash
Releasing Raise Shield immediately after blocking a skill cause the player to perform Shield Bash, dealing attack damage in an area of effect in front of you. Shield Bash inflicts stun, and also inflicts Daze if you have a Tower Shield (pure strength shield) equipped. If a skill is blocked but the enemy is too far away to target with Shield Bash, and another enemy is within range, it will automatically target the nearby enemy instead.

## See also
* Parry

## Version history

- 1.0.0: Parry and Raise Shield now have inherent gem level scaling from level 1 to 20, previously these skills only had one level. Existing items are unaffected by this change.

- 0.5.0: Parry, Shield Block and Resonating Shield no longer delay Heavy Stun buildup from decaying longer than expected.; Fixed a bug where Blink, Parry and Raise Shield were not counted as Skill uses. This also fixes a bug where using Parry or Raise Shield did not count as Channelling.

- 0.3.0: Monsters have 30% more Stun Buildup against players who have their Shield Raised, and ~12% more Stun Buildup vs players who are Parrying.; Blocking is no longer limited to Strikes and Projectiles by default. All hits that are not specifically unblockable (with the red flash) can be blocked.; Raise Shield and Parry now require you to face the enemy that is hitting you, rather than the direction from which the hit originates. Some monster skills for which directionality is unclear have been changed to be blockable from any direction using these skills.

- 0.2.0f: You will now Shield Bash if you release Raise Shield after blocking a hit from a faraway attacker, if there is a different enemy in Shield Bash range.; Raise Shield is now able to be supported by Concentrated Area.

- 0.2.0c: Fixed a bug where Raise Shield was missing the Melee type, so could not be supported by many Support Gems that required it.

- 0.2.0: Blocking a hit by raising your shield or parrying now gives you a chance to avoid accumulating heavy stun buildup equal to the chance you would otherwise have had to evade the hit.; Unified stun mechanics and terminology between players and monsters. The "stagger" that players suffer when blocking too much damage with their shield raised is now a heavy stun. Players are still unable to be heavy stunned unless a mechanic specifically states otherwise.; Players can no longer be light stunned while their shield is raised.; Releasing Raise Shield immediately after blocking a skill now performs a Shield Bash that damages and stuns enemies in front of you, and also dazes them if you're using a Tower Shield.; Added "Attack", "AoE and "Physical" gem tags.; Raise Shield can now be supported with support gems.; (Hotfix 4) Increased the damage area of Shield Bash from the Raise Shield Skill.

- 0.1.0: Introduced to the game.
