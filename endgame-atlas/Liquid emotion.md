# Liquid emotion
source: https://www.poe2wiki.net/wiki/Liquid_emotion
last_edit: 2026-12-08T19:18:55Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Delirium, Liquid emotions

{{Keyword infobox|DistilledEmotion}}
Liquid emotions are a type of currency item exclusive to Delirium encounters.

Liquid emotions may be used to instill enchantments onto amulets using a combination of three liquid emotions and grant it a notable passive from the passive skill tree while the amulet is equipped. Alternatively, it can be used to add a crafted modifier to jewels.

## Mechanics
Liquid emotions can be used individually on a jewel to remove a random modifier from a {{c|rare|Rare}} jewel and add a guaranteed crafted modifier to it. Regular liquid emotions can only be used on regular jewels, while Ancient liquid emotions can only be used on time-lost jewels. When used on a Diamond or Time-Lost Diamond, it will add any one of the three guaranteed modifiers it can add to the other jewel types. Three of the same types of liquid emotion can be combined into the next tier of liquid emotion using the Forgemaster's Bench.

Ancient liquid emotions can only drop after allocating I know your childhood fears... on the Atlas passive tree. These are used to craft on time-lost jewels instead of regular jewels. They also cannot be combined to form a higher tier liquid emotion using the Forgemaster's Bench.

### Amulet enchantment
At The Withered Hollow, there is a crafting bench called the Decanter of Madness, unlocked after killing at least five map bosses while under the effects of a delirium mirror. Once unlocked, this bench allows you to place three liquid emotions and an amulet (or any "Raven-Touched" item) to instill it with an enchantment that allocates a notable passive skill from the skill tree. This grants you that passive's effects as if it were allocated using skill points, but you cannot receive the passive's bonuses twice by manually allocating that passive on your skill tree and equipping an item that allocates that notable. The instilled passive depends on the type and arrangement of the liquid emotions.

An item's enchantment can be replaced by enchantment simply by instilling it again; if the item has multiple enchantments, one will be replaced at random. It is not currently possible to remove an enchantment altogether. It is not possible to replace an enchantment on corrupted, mirrored, or sanctified items.

Only one instilled enchantment can be placed on the item, unless otherwise stated (e.g Strugglescream). Distorted Amulet and Twisted Amulet drop with two random instilled notables; instilling a new enchantment on these amulets will replace both enchantments. Ancient liquid emotions cannot be used in place of their regular counterparts for the purpose of instilling. 

The combination required for a specific passive can be seen by holding {{key press|ALT}}. By clicking the "view notables" button in the instilling menu, or by searching CanInstill in the passive skill tree's search, it will highlight any notable passive skills that can be instilled using the combinations of liquid emotions currently in your inventory. The crafting bench also has a button opens the passive tree with CanInstill searched.

Certain combinations of liquid emotions can allocate passives not found on the passive tree.

## List of distilled emotions
{{Drop enabled base item table
|tables = liquid_emotions
|join = items._PageID=liquid_emotions._pageID
|where = items.name LIKE "%Liquid %" AND items.name NOT LIKE "Ancient%" AND items.name NOT LIKE "%Verisium%"
|orderBy = items.drop_level, liquid_emotions.tier
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

## List of ancient distilled emotions
{{Drop enabled base item table
|tables = liquid_emotions
|join = items._PageID=liquid_emotions._pageID
|where = items.name LIKE "Ancient%Liquid %"
|orderBy = items.drop_level
|large=1
|drop_level=1
|stack_size=1
|description=1
}}

## Raven-Touched items
These Delirium unique items have a chance to drop with the Raven-Touched modifier:
* Assailum
* Horror's Flight
* Perfidy
* The Auspex

A Raven-Touched Shard can be socketed into an item to give it {{c|enchanted|Raven-Touched}}.

## List of instill-exclusive passives
There are currently 17 instill-exclusive passive skills.

(See Zarokh's Gift for the passive that grants a Sinister Jewel Socket)

{{Passive skill table
|q_tables=passive_skill_stats
|q_join=passive_skills._pageID=passive_skill_stats._pageID
|q_where=
  passive_skills.id LIKE "delirium%"
|large=1
|stat_text=1
}}

## Version history
Prior to version 0.4.0, it was possible to instill waystones with up to 3 Liquid Emotions, adding an enchantment to a waystone. Maps enchanted this way have a permanent Delirium fog that persist throughout the entire map at a static Deliriousness percentage determined by the combination of Liquid Emotions. When Delirium is added this way, it is not possible to end the Delirium fog. Liquid Emotions cannot be obtained in these kinds of maps. However, Delirium monsters can still be encountered and will drop Simulacrum Splinters.

{{Version history table header}}
{{Version history table row|0.5.0|
* Liquid Emotions can now be used to craft additional mods on Jewels. These work similarly to greater essences, each having a set of specific mods that will replace a random existing mod on the item.
* Added new endgame Liquid Emotions and Ancient Liquid Emotions.
* 3 new Potent emotions from Map bosses of Delirious Maps
}}
{{Version history table row|0.4.0d|
* Passive Skill Tree Notable Anointment displays no longer require the player to first pickup a Distilled Emotion. These can be viewed by holding ALT when hovering a notable passive on any character.
}}
{{Version history table row|0.4.0|
* Waystones can no longer be instilled using Liquid Emotions.
* Delirium no longer has the reward bar indicator, instead Delirium monsters have a chance to drop Liquid Emotions.
* Delirium Bosses have a guaranteed Liquid Emotion drop and an increased chance to drop higher tier Liquid Emotions.
* Boss Waves in the Simulacrum also drop a guaranteed Liquid Emotion with a chance of being a higher tier Liquid Emotion.
}}
{{Version history table row|0.3.1b|
* Fixed a bug which allowed you to 'upgrade' Runes, Liquid Emotions and Catalysts in the Essence Stash Tab, which could cause items to be deleted in certain cases.
}}
{{Version history table row|0.3.0|
* Distilled Emotions have been renamed to Liquid Emotions.
* The 3 lowest tiers of Liquid Emotions are now called Diluted Liquid Emotions, while the 3 highest tiers are now called Concentrated Liquid Emotions, to better distinguish between the tiers.
* Diluted and Concentrated Liquid Emotions have also received new 2D art.
* Added the "CanInstill" search function to the passive skill tree, and added a shortcut in the Instilling interface. {{Undocumented}}
}}
{{Version history table row|0.2.0|
* Notable Passive Skills in the starting areas of each class can no longer be instilled (or found on Unique items like Megalomaniac). This does not fix existing items where instilled notables in the Sorceress/Witch starting area could display incorrectly on the item due to the notables being different on Witch compared to Sorceress and other classes.
}}
{{Version history table row|0.1.1|
* Distilled Emotions required to instill a Passive Skill onto an Amulet are now only displayed on the Passive Skill Tree after you have picked up your first Distilled Emotion.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* poewiki:Oil
* poewiki:Delirium Orb

{{Navbox Delirium}}
