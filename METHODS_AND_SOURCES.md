# Methods and Sources

Snapshot date: **2026-07-31**

## Source provenance

1. **Live OSRS cache** — item identities, exact item IDs, names, note/placeholder metadata, and the available cache snapshot.
2. **RuneLite public data and mappings** — standard item-variation grouping and exact-ID equipment statistics.
   - Source code and license: https://github.com/runelite/runelite
   - Item statistics endpoint: https://static.runelite.net/item/stats.ids.min.json
3. **Old School RuneScape Wiki structured content** — item acquisition evidence, equipment metadata, bonuses used for comparison, variants, and weapon combat-style categories.
   - Wiki: https://oldschool.runescape.wiki/
   - Copyright and terms: https://oldschool.runescape.wiki/w/RuneScape:Copyrights
4. **Derived rules** — regions, game stage, rules-based rarity, representative-item grouping beyond RuneLite defaults, and audited skilling eligibility.

## Collection method

1. Enumerate named item definitions from the live cache.
2. Exclude internal/test definitions and technical records that are not useful player-facing items.
3. Build a representative item list.
4. Map exact IDs to representative IDs using RuneLite variation groups plus narrow rules for notes, placeholders, doses, charges, degradation, applied ornament states, and container fullness.
5. Preserve meaningful permanent distinctions such as diary tiers, physical ornament kits, grimy/clean states, raw/cooked/burnt states, distinct components, and permanent upgrades.
6. Gather structured acquisition sources and convert them into evidence tokens.
7. Derive every detected acquisition region. Broad or unresolved sources retain `Gielinor` rather than claiming a false precise region.
8. Estimate game stage from the earliest practical self-sufficient route, including access, skill/quest requirements, source difficulty, and expected rarity. Grand Exchange value is not used.
9. Apply a documented custom rarity grouping for sorting only.
10. Join exact-ID equipment statistics to Wiki equipment and combat-style metadata.
11. Cross-check overlapping numeric equipment bonuses and record disagreements instead of silently choosing a value.
12. Export CSV and JSON from the same in-memory records.

## Acquisition evidence vocabulary

Common tokens include:

- `spawn=REGION`
- `shop=SHOP NAME`
- `provider=NPC OR SYSTEM`
- `drop=NPC OR TABLE`
- `production=ITEM OR PROCESS`
- `location=PAGE OR LOCATION`
- `location-source=LOCATION`
- `infobox=PAGE`

Evidence is deliberately retained in a compact auditable form. It is not a normalized drop-table database and does not include exact drop rates.

## Custom-field caveats

- Region, stage, rarity, skill relationships, and representative grouping are derived classifications.
- Multi-source items can legitimately list many regions.
- A global `Gielinor` tag can coexist with specific regions.
- Wiki and cache updates can change names, IDs, sources, or statistics after the snapshot date.
- The dataset does not claim that every acquisition method is present in every row.
