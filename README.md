# PoE2 knowledge base (poe2wiki.net copy)

Downloaded from poe2wiki.net for league Conquerors of Wraeclast (patch 1.0.0, Dec 11, 2026).
6496 articles; 5161 not edited since 1.0.0 carry a `status:` line, so check them against `patches/Version 1.0.0.md`.

Search: grep -ril "<term>" . (each file starts with title, source URL, last_edit, categories).

| Folder | Pages | What |
|---|---|---|
| areas-quests | 247 | areas, acts, quests, NPCs |
| ascendancy | 378 | ascendancy classes and their notables |
| currency-crafting | 547 | currency, omens, essences, runes, crafting |
| endgame-atlas | 260 | atlas, waystones, tablets, league mechanics, trials |
| items-bases | 1829 | base items, weapons, armour, jewels, flasks |
| mechanics | 434 | game mechanics and everything else |
| modifiers | 35 | modifier pages |
| monsters-bosses | 325 | monsters and bosses |
| passives | 3 | passive tree pages |
| patches | 66 | patch notes per version (newest: Version 1.0.0.md) |
| skills | 1553 | skill, support and spirit gems |
| uniques | 819 | unique items, with mod text |

Files: `_index.json` (title, folder, last_edit, categories), `_lookup.json` (mod id → text, passive → stats).

Refresh (re-download everything, about 10 min, then fill in mod text):
```
python -I _tools/kb2.py <this folder>
python -I _tools/enrich.py <this folder>
```

## License

Released under [CC BY-NC-SA 3.0](LICENSE) (attribution, non-commercial, share-alike), the license of the source wiki. Credit: poe2wiki.net contributors.
Content is copied from [poe2wiki.net](https://www.poe2wiki.net) and is licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Each page links its source. Path of Exile 2 is a trademark of Grinding Gear Games; this repo is not affiliated with them.
