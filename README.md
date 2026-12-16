# PoE2 knowledge base (poe2wiki.net copy)

Downloaded from poe2wiki.net for league Conquerors of Wraeclast (patch 1.0.0, Dec 11, 2026).
5936 articles (dead pages removed); 4570 not edited since 1.0.0 carry a `status:` line, so check them against `patches/Version 1.0.0.md`.

## Credits

All content comes from the **[Path of Exile 2 Community Wiki (poe2wiki.net)](https://www.poe2wiki.net)**, written and maintained by its volunteer editors. Thank you to every contributor. Every page here keeps a `source:` link back to its original wiki article; please edit and support the wiki itself. Stat text for mods and passives comes from the wiki's Cargo data tables.

Search: grep -ril "<term>" . (each file starts with title, source URL, last_edit, categories).

| Folder | Pages | What |
|---|---|---|
| areas-quests | 222 | areas, acts, quests, NPCs |
| ascendancy | 300 | ascendancy classes and their notables |
| currency-crafting | 690 | currency, omens, essences, runes, crafting |
| endgame-atlas | 142 | atlas, waystones, tablets, league mechanics, trials |
| items-bases | 1728 | base items, weapons, armour, jewels, flasks |
| mechanics | 252 | game mechanics and everything else |
| modifiers | 1 | modifier pages |
| monsters-bosses | 553 | monsters and bosses |
| passives | 3 | passive tree pages |
| patches | 66 | patch notes per version (newest: Version 1.0.0.md) |
| skills | 1420 | skill, support and spirit gems |
| uniques | 559 | unique items, with mod text |

Files: `_index.json` (title, folder, last_edit, categories), `_lookup.json` (mod id → text, passive → stats).

Refresh (re-download everything except the pages in `_tools/deleted.txt`, about 10 min, then fill in mod text, refile and clean). The tools are kept locally, not in this repo:
```
python -I _tools/kb2.py <this folder>
python -I _tools/enrich.py <this folder>
python -I _tools/refile.py <this folder>
python -I _tools/clean2.py <this folder>
```

## License

Released under [CC BY-NC-SA 3.0](LICENSE) (attribution, non-commercial, share-alike), the license of the source wiki. Credit: poe2wiki.net contributors.
Content is copied from [poe2wiki.net](https://www.poe2wiki.net) and is licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Each page links its source. Path of Exile 2 is a trademark of Grinding Gear Games; this repo is not affiliated with them.
