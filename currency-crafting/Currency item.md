# Currency item
source: https://www.poe2wiki.net/wiki/Currency_item
last_edit: 2026-06-25T16:21:59Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Currency items, Item classes, Item mechanics

A currency item is an item that can be used to achieve an effect, usually crafting on an item or paying a vendor.

## List of currency items
Although currency items do not follow the classic rarity system, they may sometimes be referred to within certain tiers, such as "magic" or "rare". Currency tiers of different types (e.g. Quality vs Socket currency) should not be compared to each other. The following is an estimated list based on patch notes and currency exchange gold fees:

{| class="wikitable"
|+ Caption text
|-
! Currency Tier !! Currency types
|-
| Normal || Scroll of Wisdom, Orb of Augmentation
|-
| Magic || Orb of Transmutation, Regal Shard
|-
| Rare || Exalted Orb, Orb of Alchemy, Regal Orb, Chaos Orb, Vaal Orb, Chance Shard
|-
| Unique || Orb of Chance, Orb of Annulment,  Divine Orb
|-
| Mythic || Mirror of Kalandra
|-
| Magic (Quality) || Armourer's Scrap
|-
| Rare (Quality) || Blacksmith's Whetstone, Arcanist's Etcher
|-
| Unique (Quality) || Glassblower's Bauble, Gemcutter's Prism
|-
| Rare (Socket) || Artificer's Orb, Lesser Jeweller's Orb
|-
| Unique (Socket) || Greater Jeweller's Orb
|-
| Mythic (Socket) || Perfect Jeweller's Orb
|}

### Regular currency
At higher levels, currency with Greater and Perfect tiers use an equity system such that players will find fewer lower tier currency as a percentage of lower tier currency will instead accumulate towards the drop of a higher tier currency. Between item levels 78-80, and even further between 81-82, this percentage increases significantly.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
AND (items.name LIKE "%Orb%"
OR items.name LIKE "%Whetstone%"
OR items.name LIKE "%Arcanist's Etcher%"
OR items.name LIKE "%Glassblower's Bauble%"
OR items.name LIKE "%Gemcutter's Prism%"
OR items.name LIKE "%Armourer's Scrap%"
OR items.name LIKE "%Scroll%"
OR items.name LIKE "%Kalandra%"
OR items.name = "Hinekora's Lock")
AND items.name NOT LIKE "%Fracturing Orb%"
AND items.name NOT LIKE "%Architect%"
AND items.name NOT LIKE "%Cultivation%"
AND items.name NOT LIKE "%Sacrifice%"
AND ((items.name NOT LIKE "Greater%" AND items.name NOT LIKE "Perfect%") OR items.name LIKE "% Jeweller's Orb")
|large=1
|drop_level=1
|stack_size=1
|help_text=1
|description=1
}}

### Greater currency
Greater currency can be broken down into a stack of 3 of the regular version.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
AND (items.name LIKE "%Orb%"
OR items.name LIKE "%Whetstone%"
OR items.name LIKE "%Arcanist's Etcher%"
OR items.name LIKE "%Glassblower's Bauble%"
OR items.name LIKE "%Gemcutter's Prism%"
OR items.name LIKE "%Armourer's Scrap%"
OR items.name LIKE "%Scroll%"
OR items.name LIKE "%Kalandra%")
AND items.name NOT LIKE "%Fracturing Orb%"
AND items.name NOT LIKE "% Jeweller's Orb"
AND items.name LIKE "Greater%"
|large=1
|drop_level=1
|stack_size=1
|help_text=1
|description=1
}}

### Perfect currency
Perfect currency can be broken down into a stack of 3 of the Greater version.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
AND (items.name LIKE "%Orb%"
OR items.name LIKE "%Whetstone%"
OR items.name LIKE "%Arcanist's Etcher%"
OR items.name LIKE "%Glassblower's Bauble%"
OR items.name LIKE "%Gemcutter's Prism%"
OR items.name LIKE "%Armourer's Scrap%"
OR items.name LIKE "%Scroll%"
OR items.name LIKE "%Kalandra%")
AND items.name NOT LIKE "%Fracturing Orb%"
AND items.name NOT LIKE "% Jeweller's Orb"
AND items.name LIKE "Perfect%"
|large=1
|drop_level=1
|stack_size=1
|help_text=1
|description=1
}}

### Special currency
Special currency is a variant of basic currency that can only be obtained from specific sources.
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
AND (items.name LIKE "%Fracturing Orb%"
OR items.name LIKE "%Cryptic Key%")
|large=1
|drop_level=1
|stack_size=1
|help_text=1
|description=1
|drop_text=1
}}

##### Shards
Shards of currency items are obtained primarily by disenchanting items with rarity or item sockets. These can be combined to form complete currency items by stacking them. Certain types of shards can also drop naturally like basic currency.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.name LIKE "%Shard%"
|large=1
|drop_level=1
|stack_size=1
|help_text=1
}}

### Essences
{{main|Essence}}
Essences are a type of currency item used for crafting equipment, upgrading the item's rarity and adding a guaranteed modifier or removing a random modifier on a Rare item and add a crafted modifier.

### Catalysts
{{main|Catalyst}}
Catalysts are a type of currency item that add quality to jewellery and jewels, increasing the magnitude of certain categories of modifiers. They are acquired from the Genesis Tree, which used components from Breach encounters.

### Liquid emotions
{{main|Liquid emotion}}
Liquid emotions are a type of currency item that can be used on jewels to remove a random modifier to add a crafted modifier. In The Withered Hollow, there is a crafting bench that allows you to use three liquid emotions to instill an amulet or a Raven-Touched item and add an enchantment that allocates a notable passive skill while it's equipped. They can drop from Delirium encounters.

### Preserved bones
Preserved bones are a type of currency item used for crafting equipment, jewels, and waystones, adding a desecrated modifier. They can drop from Abyss encounters.

### Atziri's Temple currency
These currencies are exclusively found in Atziri's Temple, whether as itemised versions of various crafting benches found in specific rooms, or as a reward for defeating Atziri, the Red Queen.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND (items.drop_text LIKE "%Atziri's Temple%")
  OR items.name = "Vaal Siphoner"
  OR items.name LIKE "%Orb of Sacrifice%"
|large=1
|drop_level=1
|stack_size=1
|description=1
|help_text=1
}}

### Runeforging currency
Monsters from Verisium Remnants have a chance to drop currencies used for Runeforging, which adds Runic Ward to a piece of armour or upgrade the item bases of unique equipment. Certain ores can be Runeforged to create a specific unique item.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND (items.help_text LIKE "%Verisium%")
|large=1
|drop_level=1
|stack_size=1
|help_text = 1
}}

### Alloys
{{main|Alloy}}
Alloys are a type of crafting currency obtainable from Verisium Remnants. They function identically to Perfect Essences and are compatible with omens specific to Perfect Essences.

### Fluxes
{{main|Flux}}
Fluxes can be created by forming specific runeshape combinations on a Verisium Remnant. Four of these fluxes can be used on an item to convert all resistance modifiers to a specific type. Thaumaturgic Fluxes and Perfect Flux are used to upgrade the gem level of Kalguuran gems and item granted skills, respectively.

## List of miscellaneous currency items
The following items can be considered as currency but are not usable directly.

### Omens
{{main|Omen}}
Omens are a type of currency item that can be activated to guarantee a specific effect or crafting outcome. They are automatically consumed when triggered.

### Splinters
Splinters are small pieces that drop from map encounters that, when collected to a certain number, create an item that can be used to access certain areas.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND (items.name LIKE "%Splinter%")
|large=1
|drop_level=1
|stack_size=1
|help_text = 1
}}

### Keys
Keys are items found within the Trial of the Sekhemas that can be used to open respective colour caches. Keys can only used within the Trial they were obtained in.

{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND (items.name LIKE "%Key%")
  AND items.name != "Cryptic Key"
|large=1
|drop_level=1
|description=1
}}

### Other
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency"
  AND items.name NOT LIKE "%Orb%"
  AND items.name NOT LIKE "%Whetstone%"
  AND items.name NOT LIKE "%Arcanist's Etcher%"
  AND items.name NOT LIKE "%Glassblower's Bauble%"
  AND items.name NOT LIKE "%Gemcutter's Prism%"
  AND items.name NOT LIKE "%Armourer's Scrap%"
  AND items.name NOT LIKE "%Scroll%"
  AND items.name NOT LIKE "%Kalandra%"
  AND items.name NOT LIKE "%Shard%"
  AND items.name NOT LIKE "%Essence%"
  AND items.name NOT LIKE "%Catalyst%"
  AND items.name NOT LIKE "%Liquid%"
  AND items.name NOT LIKE "%Splinter%"
  AND items.name NOT LIKE "%Key%"
  AND items.name NOT LIKE "%Verisium%"
  AND items.name NOT LIKE "%Starlit%"
  AND items.name NOT LIKE "%Crest of%"
  AND items.name NOT LIKE "%Flux%"
  AND items.name NOT LIKE "%Alloy%"
  AND items.name NOT LIKE "%Infuser%"
  AND items.name NOT LIKE "%Triskelion%"
  AND items.metadata_ID NOT LIKE "%Incursion%"
  AND items.metadata_ID NOT LIKE "%AbyssalBenchTicket%"
  AND items.name != "Hinekora's Lock"
|large=1
|drop_level=1
|stack_size=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.2.0g|
* Gold, Magic Currency, Quality Currency, Flasks, Charms, and Runes are now much less likely to drop from monsters with high Item Rarity. These three changes generally result in around 20-30% more Rare Currency (Exalted Orbs, Orbs of Alchemy, Regal Orbs, etc).
}}
{{Version history table row|0.1.0c|
* Campaign bosses killed after the first kill will now drop less currency items, replacing them with other items.
* Lowered the drop rate of Artificer's Orb and distributed it to Lesser Jeweller's Orb.
* Lowered the drop rate of Chaos Orb and distributed it amongst the other more valued Currency Items (Like Regal Orb, Exalted Orb).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Items}}

{{Sister|poewiki=Currency}}
