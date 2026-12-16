# Lineage support gem
source: https://www.poe2wiki.net/wiki/Lineage_support_gem
last_edit: 2026-12-13T22:53:38Z
categories: Gem tags, Support gems

Lineage support gem or simply lineage supports are a subcategory of support gems that grant more powerful bonuses with additional restrictions or have unique mechanics not found on regular support gems. They can be considered as the equivalent of unique items for support gems.

__TOC__

## Mechanics
Unlike regular support gems, a character may only use a single copy of each lineage support gem. This limit can be bypassed by equipping Solus Ipse, which increases the limit to three copies, each on different skills. Most of lineage support gems have a level requirement of 65 (with some exceptions like Kurgal's Leash which have 25) in addition to the usual attribute requirement per support gem.

Certain lineage support gems are considered variations of existing support gems (e.g. Ratha's Assault shares a category with Double Barrel I); other lineage support gems are completely unique (e.g. Rakiata's Flow). A single active gem can only be supported by a single lineage support gem from each specific category (e.g. Breachlord), including its non-lineage version. As an example, you cannot have both Armour Demolisher II support and Uruk's Smelting socketed into the same active gem.

## Acquisition
Lineage support gems cannot be engraved using an Uncut Support Gem and can only be found as random global pool drops or as rewards or drops from certain encounters or bosses in the endgame, depending on the specific lineage support gem. Their relative rarities vary.

### Global drop lineage supports
The following lineage support gems can drop anywhere:

{{Drop enabled gem table
|where=items.class_id="Support Skill Gem"
   AND skill_gems.gem_tags HOLDS "Lineage"
   AND items.is_drop_restricted = false
   OR items.name = "Bhatair's Vengeance"
|gem_tier=false
|drop_level=1
}}

### Drop-restricted lineage supports
The following lineage support gems can only be found from certain encounters or bosses:

{{Drop enabled gem table
|where=items.class_id="Support Skill Gem"
   AND skill_gems.gem_tags HOLDS "Lineage"
   AND items.is_drop_restricted = true
   AND items.drop_text LIKE "%Drops%"
   OR items.name = "Zarokh's Revolt"
|orderBy = items.drop_text, items.name
|gem_tier=false
|drop=1
}}

## Drop-disabled lineage supports
The following lineage support gems are no longer obtainable:

* Brutus' Brain

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* World-Drop Lineage Supports are now less common overall. Specific Lineage supports have been adjusted relative to others.
}}
{{Version history table row|0.3.1|
* Enabled the Romira's Requital and Kalisa's Crescendo Lineage Support Gems, which were mistakenly not able to drop. They are now in the global drop pool.
}}
{{Version history table row|0.3.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Navbox Skills}}
