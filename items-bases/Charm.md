# Charm
source: https://www.poe2wiki.net/wiki/Charm
last_edit: 2026-12-08T15:30:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Charms, Item classes

{{keyword infobox|Charm}}
Charm is an item class of trinkets that function somewhat similarly to utility flasks from the first Path of Exile. Charms gain charges from killing monsters or refilling at wells and will trigger automatically to grant defensive bonuses or immunities to negative status effects.

__TOC__

## Mechanics
Charms cannot be activated manually. While a charm has sufficient charges, it is used automatically when it meets the conditions specified by its implicit modifier. When used, they will grant its effect for the listed charm duration. It cannot be reused until the duration expires.

If two charms of the same type are equipped, meeting the activation requirements will only activate one charm at a time. Different charm types can activate simultaneously.

Charms gain charges from killing monsters, using the Well, or activating a checkpoint, the same way flasks do. Charms can also roll a modifier that grants a small number of charges each second. Unequipping a charm will remove all charges on the charm.

Additional charm slots can be gained from belt implicits and passives. The quest {{ql|Ancient Vows}} grants +1 charm slot as a reward. Up to 6 charm can be equipped at a time. 

Charms can only be {{c|normal|normal}}, {{c|magic|magic}} or {{c|unique|unique}}. There are no {{c|rare|rare}} charms.

Quality on charms increases the duration of the charm's effect by the quality percentage. Currently, the only way to obtain a charm with quality is to have it drop randomly with quality or by corrupting it.

## List of charms
{{main|List of charms}}
{{:List of charms}}

## List of unique charms
{{main|List of unique charms}}
{{:List of unique charms}}

## List of charm modifiers
{{main|List of modifiers for charms}}

## Related unique items
There are non-charm unique items have effects related to charms:
{{Drop enabled unique item table
|where=items.class_id != "UtilityFlask" AND items.explicit_stat_text LIKE "%charm%"
|large=1
|base_item=1
|level=1
|stat=1
}}

## Related passive skills
The following passive skills are related to charms:
{{Query base passive skills
|where=
  passive_skill_stats.id LIKE "%charm%"
}}

### Ascendancy passive skills
The following Ascendancy passive skills are related to charms:
{{Query ascendancy passive skills
|where=passive_skill_stats.id LIKE "%charm%"
}}

### Keystones
The following Keystones are related to charms:
{{Query keystone passive skills
|where=
     passive_skills.stat_text LIKE "%charm%"
}}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* You can now have up to a maximum of 6 Charm Slots (previously 3).
}}
{{Version history table row|0.2.0f|
* Belts level 30 and above now have implicit modifiers with 1-2 Charm Slots, while Belts level 60 and above now have implicit modifiers with 1-3 Charm Slots. This only affects new Belts found after this patch has been deployed.
* The explicit modifiers for additional Charm Slots on Belts can no longer roll.
* Massively increased the values on the Prefixes that Restore Life, Mana or grant Guard when Charms are used. You can update existing items to the new values with a Divine Orb.
* All Charms but the Golden Charm have had their maximum Charges halved and their Charges per Use Halved, making them refill more quickly.
* Fixed a bug where Unique Charms could not be chanced.
}}
{{Version history table row|0.1.1c|
* Added Charms to the controller HUD.
}}
{{Version history table row|0.1.1|
* Charms now play an effect on your character when they are automatically used.
* Charms now display their number of charges and when they're active.
}}
{{Version history table row|0.1.0e|
* The Charm helper text has been updated to indicate that you cannot have more than three Charm Slots unlocked, so that we can add more sources of it in the future.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}
