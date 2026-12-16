# List of support gems
source: https://www.poe2wiki.net/wiki/List_of_support_gems
last_edit: 2026-12-11T20:51:21Z
categories: Articles with missing files, Item lists, Support gems

This is a list of support gems that can be engraved from an Uncut Support Gem or be obtained from Verisium Remnants.

## Support gems
There are {{Item count|tables=skill_gems|join=items._pageId=skill_gems._pageId||where = items.drop_enabled = true AND items.class_id LIKE "Support Skill Gem" AND skill_gems.gem_tags HOLDS NOT "Lineage"}} support gems.

{{#cargo_query:
|tables = items, skill_gems, skill_levels
|join on = items._pageId=skill_gems._pageId , skill_gems._pageId=skill_levels._pageId
|where = items._pageNamespace = 0 AND items.class_id = "Support Skill Gem" AND skill_gems.gem_tags HOLDS NOT "Lineage" AND items.is_in_game = true AND items.drop_enabled = true AND skill_levels.cost_multiplier IS NOT null
|fields = CONCAT('{{il{{!}}page=', items._pageName, '}}')=Gem, skill_gems.gem_tier=Tier,
  IF(skill_gems.strength_percent      > 0, "+5", "")=STR,
  IF(skill_gems.intelligence_percent  > 0, "+5", "")=INT,
  IF(skill_gems.dexterity_percent     > 0, "+5", "")=DEX,
  IF(skill_levels.cost_multiplier != 100, CONCAT(skill_levels.cost_multiplier, "%"), "")=Cost/Reservation
Multiplier,
  IF(skill_levels.spirit_reservation_flat IS NOT NULL, CONCAT(skill_levels.spirit_reservation_flat, " Spirit"), "")=Additional
Reservation
|order by = skill_gems.gem_tier, skill_gems.primary_attribute, items.name
|format = table
|limit = 1000
}}

### List of disabled support gems
The following support gems can no longer be engraved from the Gemcutting menu. Existing copies can be found in permanent leagues.
{{Gem table
|tables=skill_gems
|join=skill_gems._pageID=items._pageID
|where=items.class_id IN ("Support Skill Gem") AND items.drop_enabled = false AND items.is_in_game = true AND skill_gems.gem_tags HOLDS NOT "Lineage"
}}

## Version history
{{Version history table header}}
{{Version history table row|0.4.0|
* Added over 35 new Supports.
* Also introduced over 8 new Lineage Supports, much more powerful Supports that are only available in Endgame.
* Support gem compatibility of all equipped skills is now shown when hovering a support gem in the gemcutting interface.
}}
{{Version history table row|0.3.0|
* We've added 11 new Support Gems with 0.3.0.
* We've also introduced 40 Lineage Supports, much more powerful Supports that are only available in Endgame.
* A number of Support Gems with simple effects have been renamed with names that more obviously hint at their functionality.
* Blood in the Eyes, Discombobulate, Unsteady Tempo, Unabating{{sic}}, Unbending, Untouchable, and Unyielding can no longer be engraved in the Gemcutting menu, and existing Gems will be deleted upon logging in.
}}
{{Version history table row|0.2.0|
* Added over 100 new Supports.
}}
{{Version history table row|0.1.0e|
* Added Tremors and Bidding.
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

## See also
* List of lineage support gems
* List of skill gems
* List of spirit gems

{{Navbox Skills}}
{{sister|poewiki}}
