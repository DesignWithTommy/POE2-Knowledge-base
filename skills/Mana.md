# Mana
source: https://www.poe2wiki.net/wiki/Mana
last_edit: 2026-12-14T15:46:46Z
categories: Pages with broken skill links, Resources

{{Tooltip info
| name                   = Mana
| description            = Most Skills cost Mana to use. Slowly regenerates over time.
}}
Mana is a resource that can be used to pay for the costs of many skills. Mana cost is spent throughout the skill instead of on use; cancelling the skill or getting stunned will not consume mana. Most skills can be cancelled, with dodge roll forcibly cancelling most skills. The default attack does not cost mana. Mana naturally regenerates over time at a low rate. Using a skill with insufficient mana causes a blue visual effect near the character and plays a sound effect.

__TOC__

## Mechanics
### Base stats
Mana starts at 34 for level 1 characters, before factoring additional mana from intelligence.

Characters gain +4 maximum Mana per Player Level, +2 maximum Mana per intelligence.

All characters have a default mana regeneration rate of 4% of maximum mana per second.

### Low mana
The player is considered to be on low mana if they are at 35% of maximum mana or lower.

### Full mana
The player is considered to be on full mana if they are at 100% of maximum mana or higher through overflow, unless mana is being reserved.

## Related gems
{{Drop enabled base item table
|where= (items.stat_text LIKE "%mana%" AND items.class_id LIKE "%Gem%")
|large=1
|level=1
|stat=1
}}

## Related base items
{{Drop enabled base item table
|where= (items.stat_text LIKE "%mana%") AND items.class_id NOT LIKE "%Gem%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Unique Items
### Flat Maximum Mana
{{Drop enabled unique item table
|where=items.stat_text LIKE "%to maximum mana%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Increased/Reduced Maximum Mana
{{Drop enabled unique item table
|where= (items.stat_text LIKE "%increased maximum mana%") or (items.stat_text LIKE "%reduced maximum mana%")
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana Regeneration
{{Drop enabled unique item table
|where= items.stat_text LIKE "%mana regeneration%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}
### Mana Recovery
{{Drop enabled unique item table
|where= items.stat_text LIKE "%mana recovery%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana Cost
{{Drop enabled unique item table
|where= items.stat_text LIKE "%mana cost%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana Per/On Kill
{{Drop enabled unique item table
|where= items.stat_text LIKE "%mana per enemy killed%" OR items.stat_text LIKE "%mana on kill%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Mana Recoup
{{Drop enabled unique item table
|where= items.stat_text LIKE "%recouped as mana%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

### Other Mana Related
{{Drop enabled unique item table
|where= 
    items.stat_text LIKE "%mana%"
    AND items.stat_text NOT LIKE "%to maximum mana%"
    AND items.stat_text NOT LIKE "%increased maximum mana%"
    AND items.stat_text NOT LIKE "%reduced maximum mana%"
    AND items.stat_text NOT LIKE "%mana regeneration%"
    AND items.stat_text NOT LIKE "%mana recovery%"
    AND items.stat_text NOT LIKE "%mana cost%"
    AND items.stat_text NOT LIKE "%mana per enemy killed%" 
    AND items.stat_text NOT LIKE "%mana on kill%"
    AND items.stat_text NOT LIKE "%recouped as mana%"
|large=1
|base_item=1
|class=1
|level=1
|stat=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{sister|poewiki}}
