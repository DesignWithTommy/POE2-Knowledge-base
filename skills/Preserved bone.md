# Preserved bone
source: https://www.poe2wiki.net/wiki/Preserved_bone
last_edit: 2026-11-30T04:40:27Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Abyss, Currency items, Item classes, Pages with broken skill links

Preserved bones, also known as Abyssal bones, are a type of currency that can be used on specific classes of {{c|rare|rare}} items to add a desecrated modifier. If the affixes of an item are full, it will remove a random affix first. They can be obtained from Abyssal Troves that can be found by completing Abyss encounters or inside of an Abyssal Depths.

## List of preserved bones
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.metadata_ID LIKE "%AbyssalBenchTicket%" AND items.metadata_ID NOT LIKE "%Breach%"
|orderBy = items.drop_level, items.name
|large=1
|drop_level=1
|description=1
}}

### List of miscellaneous bones
{{Drop enabled base item table
|where = items.class_id = "StackableCurrency" AND items.metadata_ID LIKE "%AbyssalBenchTicket%Breach%"
|large=1
|drop_level=1
|description=1
|drop_text=1
}}

### Drop-disabled
{{Drop disabled base item table
|where = items.class_id = "StackableCurrency" AND items.metadata_ID LIKE "%AbyssalBenchTicket%"
|large=1
|drop_level=1
|description=1
}}

## Version history
{{Version history table header}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Abyss}}
{{Navbox Items}}
