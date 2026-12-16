# Gem
source: https://www.poe2wiki.net/wiki/Gem
last_edit: 2026-12-15T11:28:36Z
categories: Gems, Skills

Gems are a type of item that either grants a skill (skill gem) or modifies a skill (support gem) when placed into a gem socket.

There are currently {{Drop enabled gem count|where =items.class_id="Active Skill Gem"}} different skill gems, {{Drop enabled gem count|where =items.class_id="Meta Skill Gem"}} different meta skill gems and {{Drop enabled gem count|where =items.class_id="Support Skill Gem"}} support gems in the game, for a total of {{Drop enabled gem count}}. 

__TOC__

## Skill gems
{{Main|List of skill gems}}

Skill gems can be socketed in the skill panel to gain an active skill which can be assigned on the player's keybinds. Up to 9 skill gems can be bound simultaneously by default. The number of skill gems you can have socketed at one time can be increased with an Unset Ring or the Instill-exclusive passive, Augmented Flesh.

Characters need to meet the skill gem's level and attribute requirements to be able to use it. Level and attribute requirements increase as a skill gem is leveled up.

When creating a skill gem using an page=Uncut Skill Gem, it will be engraved at a gem level matching that of the uncut gem. Skill gems can be levelled up further using an page=Uncut Skill Gem up to level 20. A Gemcutter's Prism adds 5% quality to a skill gem, up to 20%.

### Corruption
Corrupting a skill gem can cause it to gain or lose a skill level, gem socket, or quality. 
* Corruption effects that add or subtract a gem level are innate to the skill gem and works independently from the gem's actual level.
* A skill gem can have up to 23% base quality via corruption.
* Corruption cannot cause a skill gem to have more than 5 sockets.

Corrupted gems can be leveled using an Uncut Skill Gem.

When double corrupting a skill gem with Crystallised Corruption, it cannot roll the same effect as the corruption effect it already had (Ex. you cannot get +1 to gem level on a corrupted gem that already has a +1 to gem level corruption).

### Kalguuran skill
Kalguuran skills are special types of skill gems that can be acquired from Verisium Remnants. Kalguuran skills have no attribute requirements and are not aligned to any attribute. All Kalguuran skills use Runic Ward, either as their skill cost or interacting with Runic Ward in some way. Kalguuran skill gems can have their levels upgraded using a Thaumaturgic Flux.

## Spirit gems
{{Main|List of spirit gems}}
Spirit gems, or persistent buff skill gems, are special skill gems which can only be created using an Uncut Spirit Gem. They can be socketed to gain access to skills that grant persistent buffs, trigger other skills, or to summon permanent minions. These gems have require the reservation of spirit in order to gain their effect.

Spirit gems can be supported by support gems, but this will often increase the reservation based on the support gem's cost multiplier. Other support gems may incur a flat spirit reservation instead which does not scale.

Similar to skill gems, characters need to meet the spirit gem's level and attribute requirements and sometimes weapon requirements to be able to use them.

Skills granted by spirit gems can be activated in the skill panel by right-clicking the desired spirit gem. They may also have a skill component which can be used directly.

Spirit gems can be corrupted and uses the same results as skill gems.

## Support gems
{{Keyword infobox|ConnectedGem}}
{{Main|List of support gems}}
Support gems can be socketed into individual skills; these modify the effects of the supported skill. Each gem is limited to two support slots at start, with up to three additional supports available via the use of Jeweller's Orbs. Skills granted by items and Ascendancy skills can also have sockets; their number of sockets is based on the item's item level or your character level, respectively.

You cannot have multiple support gems that share the same category socketed to the same skill. Additionally, only one copy per rank of support gems that add a spirit reservation is allowed across all your skills; for example, you cannot socket more than one copy of Herbalism I, but you can socket Herbalism II in another skill.

The total number of support gems of each color are limited by the corresponding stat totals of the character, with 5 points of the stat allowing one support of that color.

* Strength - Red
* Dexterity - Green
* Intelligence - Blue

For example, a character with 20 Strength, 40 Dexterity and 30 Intelligence would be able to use a total of 4 red, 8 green and 6 blue support gems.

Support gems cannot be corrupted or leveled.

Connected: Support gems count as connected as long as they not disabled and support the skill they are socketed into. They count as connected if they support a meta skill or any skills socketed in that meta skill. This feature is only used for certain mechanics such as Gemling Legionnaire's Integrated Efficiency.

### Lineage support gems
{{Main|List of lineage support gems}}
Lineage support gems are special types of support gems. These cannot be crafted using Uncut Support Gems and can only be found as drops from the core drop pool or specific bosses.

Only one copy of each Lineage support gem can be socketed across all your skills. Solus Ipse allows you to socket up to three copies of the same Lineage support gem on different skills.

### Kalguuran support
Kalguuran supports are special types of support gems that can be acquired from Remnant encounters. They do not require attribute points to socket and are not aligned to any attribute. Kalguuran supports have effects that scale or interact with Runic Ward.

## Gemcutting
{{main|Gemcutting}}

The Gemcutting menu lets you turn an uncut gem into a skill, support, or spirit gem. Gems are catagorized by character classes.

## Gem Reshaping
The Hooded One (or Doryani in the endgame) will allow you to pay gold to exchange a cut gem for an uncut gem of the same type and level. Note that this will remove the gem's quality and sockets. Corrupted gems cannot be reshaped.

Drop restricted gems such as lineage support gems cannot be exchanged.

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* The Hooded One can now reshape your skill and support gems in exchange for gold, turning them into an uncut gem of the matching type and level. Gems that cannot be crafted using an uncut gem cannot be reshaped.
* Support Gem Effects with a trigger that dealt Attack or Spell Damage are now able to be socketed into Spells and Attacks to deal Spell or Attack Damage, matching the skill it is supporting. This change affects the following existing Support Gems: Accelerated Growth, Accelerated Growth II, Catalysing Elements, Electromagnetism, Fan the Flames I, Fan the Flames II, Mana Flare, Living Lightning I, Living Lightning II, and Static Shocks.
* Support gems no longer assume that attacks hit enemies, meaning that attacks that do not hit (currently Hollow Form and throwing a Trap) will no longer be supported by many support gems. These gems will still support skills socketed into Hollow Form or the Trap's triggered skill if possible. The main effect of this change is to prevent misleading socketing of support gems that cannot support the damaging skill, which could previously be socketed into Hollow Form despite having no useful effect. Many support gems that support attacks have had their descriptions adjusted to reflect this change.
* Support gems will now try to upgrade in place if a Support gem of a higher tier is crafted while a Skill tab is selected.
* The popup that appears when hovering over a Support Gem to indicate which of your skills it can support has been reworked to be easier to read, and provide more clear information in the case where a single gem grants multiple skills.
* Some Skill Gems now show additional recommended Support Gems based on other Skill Gems you have equipped.
}}
{{Version history table row|0.3.0|
* You can no longer socket multiple copies of the same Skill Gem into your main skill sockets. Skills not granted by gems and skills socketed into Persistent Buff Skill Gems do not count towards this limit. You can still have multiple copies of Spectres or Tamed Beasts, but only one of each kind of monster.
* Attribute Requirements on Skill Gems have been lowered, particularly at endgame. Endgame Skill Gems on average have around ~20-25% less Attribute Requirements.
* Removed the restriction of having one of each support gem per character. You can use as many copies as you like.
* Many Supports now have multiple tiers as you progress through the game, providing different stat values, additional stats, or perhaps working a bit different to their lower-tier counterparts. Due to these changes, many existing support gems (which will now be tier 1 for cases where multiple tiers now exist) have received small numerical balance changes, and the effects of some support gems have been combined into a single gem.
* We've also introduced 40 Lineage Supports, much more powerful Supports that are only available in Endgame.
* Having a Skill with socketed Support Gems you do not meet the attribute requirements for now disables just those Supports instead of disabling the entire Skill.
* Skill and Persistent Buff Gems now sell to vendors for gold based on their level and quality.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
{{sister|poewiki}}
