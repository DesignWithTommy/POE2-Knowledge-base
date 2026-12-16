# Receiving damage
source: https://www.poe2wiki.net/wiki/Receiving_damage
last_edit: 2026-09-08T05:15:34Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles needing updates, Damage, Pages with broken item links, Pages with broken skill links

{{update|reason=This page was adapted from the sister page on poewiki. Mechanics may need to be re-tested to confirm the proper order of operations.}}
Receiving damage involves several steps to determine whether the damage hits, how much damage is dealt by the attacker, how much of that damage is prevented by the defender's mitigation, and what resources (e.g. life, energy shield) are ultimately lost as a result. 

## Order of operations
The list below displays the order of operations when an attacker attempts to damage a defender:

Avoiding the hit:
  
    Manually avoiding hits via movement
    Damage avoidance frames from dodge roll
    Avoidance of projectiles
    Evasion against (vs accuracy of) attacks or monster skills
  
These are the only defensive mechanics that prevent a hit from occurring, including preventing all on-hit effects. Other forms of mitigation cannot prevent a hit, even if they reduce damage taken to 0. 
Before being Hit:

Effects such as Defiance of Destiny's Gain #% of Missing Life before being Hit by an Enemy occur immediately after the defender fails to prevent the hit. (Regular when-hit or on-hit effects do not apply until after all other steps on this page.) 

Calculating unmitigated damage: 
 
   
Flat damage
* Flat damage is Base damage + All Added damage
* Base damage is typically the damage as found on martial weapons for attacks or the skill gem for spells. Unarmed attacks and minions also have independent base damage.
* Added damage is damage added to a skill through conditional stats, support gems, equipment (e.g. rings), or certain skill mechanics such as Flame Wall with projectiles.
* Most damage sources have a minimum and a maximum value, Flat damage is calculated by adding minimum values together and maximum values together for damage of the same type
** for example: {2-4 fire damage} as base with {3-5 added fire damage} and {1-6 added lightning damage} gives {5-9 fire damage and 1-6 lightning damage} as flat damage

    Damage conversion
* Regular conversion modifiers change a percentage of one damage type's flat damage into another, for example #% of Physical Damage Converted to Fire Damage.
* Gain conversion modifiers add a percentage of one damage type's flat damage as another damage type, for example Gain #% of Damage as Cold Damage.
* All sources of conversion apply simultaneously, as a two-step process:
** Step 1. Skill-based conversion: occurs first. This includes conversion inherent to skills, whether from skill gems, or skills granted by items or (Ascendancy) passive skills.
*** Includes: Eye of Winter, Twister, Detonating Arrow, Glacial Cascade.
** Step 2. Global conversion: the output from Step 1 is then affected by global conversion from items, buffs, support gems, or passive skills.
*** Includes: Extraction, Archmage, Mana Tempest, Infernal Cry.
* Step 1 and Step 2 conversions are sequential and Regular conversion exceeding 100% of any original damage type is scaled down to 100% at each step.
* Gain conversion modifiers stack additively within each step, but multiplicatively between Step 1 and Step 2.
* Certain support gems such as Embitter applies to both Step 1 and Step 2 conversion.

    Damage multipliers
* All applicable increased and reduced modifiers stack additively, then applied as a single multiplier to the portion of damage they apply to. This also includes conditional increased and reduced modifiers.
** for example, for a spell doing fire and lightning damage with 50% increased fire damage, 30% increased lightning damage and 10% increased spell damage: fire damage would be multiplied by 1.6 and Lightning damage would be multiplied by 1.4.
* All more and less modifiers apply independently, multiplicative against each other, unless the multiplier is from the same source (e.g. 10% more Damage per Stage would deal 50% more damage at 5 stages).
* This includes modifiers to minimum or maximum damage range (e.g. Heft, Ryslatha's Coil) which apply after conversion.

    Critical hits
If a hit succeeds in landing a critical hit, the damage is multiplied by its critical damage bonus. By default, this is +100% (200%) of base damage, and can be modified further. The extra damage from critical damage bonus can be reduced by Take #% reduced Extra Damage from Critical Hits or Take no Extra Damage from Critical Hits (e.g. The Brass Dome). For example, Take 60% reduced Extra Damage from Critical Hits will cause a critical hit from a monster with +200% critical damage bonus.

If a hit that would deal a critical hit can be evaded, the evasion check applies again at this step. If the evasion check succeeds, the critical hit is downgraded to a non-critical hit. This does not affect evasion's entropy value.

Rolling for damage:

After the previous multipliers are applied to the hit's minimum and maximum damage range, it now randomly chooses a number within this range. If the attacker's damage is lucky, or damage against the defender is unlucky, damage rolls twice and ignores the lower value. Similarly, if the attacker's damage is unlucky, damage rolls twice and ignores the higher value. This does not affect rolls for other mechanics (e.g. crit, ailments, block, suppression). 

Doubling/tripling damage:

Modifiers that double or triple damage apply after other offensive damage modifiers. 
  

Cannot take damage:

Damage is removed by modifiers that make the defender unable to take damage, such as Cannot take Reflected Physical/Elemental Damage or Proximal Tangibility. This step is not considered 'preventing' damage (e.g. for Wandering Reliquary). It should not be confused with damage immunity, which applies later. 

Damage taken as/damage shift: 

Incoming damage can be taken as (or shifted to) another damage type. It is usually done by utilizing an item which offers the #% of X Damage taken as Y modifier (e.g. Cloak of Flame).

This is not conversion, though it is mechanically similar. Damage types can only be shifted once and all damage shift effects apply simultaneously. Additionally, damage shift is not proportional when exceeding 100% of a base damage type; for example, if a player has 120% physical to fire damage shift, they will take more base fire damage than they would have originally taken as physical.  

Similar to conversion with damage modifiers, shifted damage is only affected by mitigation for its final damage type. For example, if physical damage is taken as fire, the shifted fire damage will not be affected by physical damage reduction.

Damage mitigation:
   
    Cannot take X damage applies again here, preventing damage that wasn't already removed before the damage taken as step. This step does count as preventing damage.
    Immunities prevent 100% of damage, such as Chaos Inoculation preventing chaos damage. 
    Damage avoidance offers a chance to prevent damage entirely, for example with Elusive.
    Damage reduction, not to be confused with reduced damage taken, mitigates damage types it exists for. By default, 'damage reduction' is only gained from armour and #% additional Physical Damage Reduction against physical damage, but certain modifiers or stats can allow damage reduction to apply to other damage types (e.g. Blackbraid or Doryani's Prototype), or allow different stats to contribute to damage reduction (e.g. Invoker's ...and Protect me from Harm). Damage reduction occurs before resistances, unlike in POE1. and is calculated independently per damage type.
    Resistance mitigates elemental and chaos damage. Effects such as exposure or area penalties apply here. The attacker's penetration applies afterward to the final resistance value, though it cannot penetrate below 0% resistance. If the resistance is at 0% or negative, penetration has no effect.
  

Modifying damage taken: 

After damage mitigation has calculated base damage taken, modifiers to damage taken are applied. Flat modifiers are applied first, then the sum of all increases/reductions, and lastly all more or less multipliers independently:

{| class="wikitable"
|-
  ! Order 
  ! Modifier 
  ! Examples
|-
  | 1 
  | ±# X Damage taken from Y
  | Ashrend 
 Astramentis 
 Fairgraves' Curse
|-
  | 2 
  | #% increased/reduced X Damage taken
  | {{stl|Shock}} 
 Withered 
 Intimidate
|-
  | 3
  | #% more/less X Damage taken
  | Toughness 
 The Dancing Mirage 
 Keeper of the Arc
|}

Deflection

Deflection reduces damage after damage taken modifiers, but still applies for ailments. 

Stun, Pin and ailment thresholds:

Stun, Pin and elemental ailment chance/buildup is rolled based on damage at this point.

Blocking the damage: 

Block rolls to prevent all damage from a hit, or a percentage of damage with modifiers like Turtle Charm. Block also prevents most of the attacker's on-hit effects, including triggers. X when you Block effects occur in this step, before damage taken (if any). Block does not prevent stun or freeze.   

Final damage taken:

Effects that count the amount of damage taken by the player use the damage value at this point. The difference between this damage and the damage at the start of the 'damage mitigation' step is considered prevented damage for effects like Wandering Reliquary. 
After an undocumented change in 0.4.0, prevented damage now also includes damage mitigation from block. 

Applying damage and losing resources:

Damage (or a portion thereof) is taken from resources in the following order. Any remaining damage will be taken from the next resource. Some effects allow damage to bypass a resource, in which case the bypassing damage will apply directly to the next resource instead.

From other entities or effects:
  
    Damage redirection: effects that cause damage to take resources from other entities "before you", e.g. Loyalty. Each unique effect is multiplicative, though identical sources of the same stat (e.g. multiple copies of Loyalty) stack additively. 

    Buffs that intercept damage to consume the buff "before your Life, (Mana) or Energy Shield", such as Guard or Sorcery Ward.

   From the defender's resources:

    Damage is taken from energy shield before life, unless damage can bypass energy shield.
    
        Chaos Damage inherently removes twice as much energy shield as the damage value. This does not affect the actual damage dealt. If damage of multiple damage types is dealt simultaneously, the chaos damage will be prioritized against energy shield first to maximize the doubled loss.
        Bleeding and Poison deal damage over time bypassing energy shield.
        Energy shield recharge is interrupted when energy shield or the resource it is protecting is lost due to damage, unless recharge explicitly cannot be interrupted (e.g. Energy Barrier).
        If Eternal Youth is allocated, only directly losing life due to damage will interrupt life recharge. Life loss over time (e.g. from Grasping Wounds) does not interrupt life recharge. Spending or sacrificing life does not interrupt recharge.
    

    #% of the remaining damage is removed from mana, if granted by an effect such as Mind over Matter.

Life loss can be prevented by various effects. Effects that grant #% of life loss prevented are multiplicative rather than additive. Life loss cannot be further mitigated.

    #% of life loss from damage is prevented through Grasping Wounds and an equal amount of life loss is applied over time over 4 seconds.
    The remaining damage is removed from Life. Life does not protect any other resource. If all Life is removed, you die.

    Death from hits can be prevented (e.g. The Barrow Dweller). This will leave the player at 1 life instead if the effect occurs. Death from damage over time, life loss over time, or instant death effects (e.g. Drowning) cannot be prevented.

## Damage over time
Damage over time generally follows the same principles; however, damage over time does not hit, bypassing many hit-based defensive mechanics such as evasion, armour, block, etc. Damage over time occurs at the start of each server frame, before potential hit damage, though after over-time recovery.

While damaging ailments are applied by hits, their damage is calculated as a percentage of the hit's damage before mitigations. This percentage is modified by ailment magnitude; no other damage multipliers will apply to prevent "double-dipping". Mitigation applies to damage over time after this independently of hit damage. This prevents debuffs like ignite from scaling twice with stats like #% increased Fire damage, but also prevents it from being mitigated twice by Fire Resistance.

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## References
{{reflist|refs=

}}

{{sister|poewiki}}
