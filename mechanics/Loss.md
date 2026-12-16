# Loss
source: https://www.poe2wiki.net/wiki/Loss
last_edit: 2026-09-24T00:09:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Articles with missing files, Game mechanics, Resources

Loss refers to effects which deduct life, mana, or energy shield. Lost resources are not considered to be damage or part of a skill's cost.

## Mechanics
### Life loss
{{keyword infobox|LifeLoss}}
Skills which inflict life loss do not scale with damage modifiers since it is not considered to be damage. Similarly, life loss cannot be mitigated with defensive modifiers or absorbed or redirected in any way (e.g. Energy shield, Mind Over Matter, Guard). Life loss is directly subtracted from the target's life value and is never considered to be a hit nor damage over time.

Unlike sacrificed life, life loss can reduce a character's life to 0 and kill them.

## Skill Gems
### Active skill gems
The following skill gems are related to Loss:
{{Skill table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Active Skill Gem" 
  AND (items.stat_text LIKE "%lose%life%" OR items.stat_text LIKE items.stat_text LIKE "%lose%mana%" OR items.stat_text LIKE items.stat_text LIKE "%lose%energy%shield%"
    OR items.stat_text LIKE "%life%loss%" OR items.stat_text LIKE items.stat_text LIKE "%mana%loss%" OR items.stat_text LIKE items.stat_text LIKE "%energy%shield%loss%")
}}

### Support skill gems
The following support gems are related to Loss:
{{Skill table
|tables=skill_gems
|join=items._pageID=skill_gems._pageID
|where=items.class_id="Support Skill Gem"
  AND (items.stat_text LIKE "%lose%life%" OR items.stat_text LIKE items.stat_text LIKE "%lose%mana%" OR items.stat_text LIKE items.stat_text LIKE "%lose%energy%shield%"
    OR items.stat_text LIKE "%life%loss%" OR items.stat_text LIKE items.stat_text LIKE "%mana%loss%" OR items.stat_text LIKE items.stat_text LIKE "%energy%shield%loss%")
}}

## Related unique items
### Life loss
{{Drop enabled unique item table
|where= items.stat_text LIKE "%lose%life%" OR items.stat_text LIKE "%life%loss%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana loss
{{Drop enabled unique item table
|where= items.stat_text LIKE "%lose%mana%" OR items.stat_text LIKE "%mana%loss%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Energy shield loss
{{Drop enabled unique item table
|where= items.stat_text LIKE "%lose%energy%shield%" OR items.stat_text LIKE "%energy%shield%loss%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## See also
* Sacrifice (keyword)
