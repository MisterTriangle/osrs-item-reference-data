# Plain-English Guide

## What this is

This is a large reference table for OSRS items. It answers questions such as:

- What exact game ID belongs to this item?
- Which state-only IDs represent the same underlying item?
- In which regions can the item be obtained?
- Is it broadly Early, Mid, Late, or Endgame by self-sufficient progression?
- Is it related to a skill, and why?
- If it is equipment, what are its bonuses?
- If it is a weapon, which combat styles does it use?

## Which file should I use?

- Use `osrs-item-records.csv` for the main item list.
- Use `osrs-item-id-map.csv` when your program starts with an exact cache/inventory item ID and needs the representative item.
- Use `osrs-equipment.csv` for armour, weapons, bonuses, attack speed/range, and attack styles.
- Use `osrs-skilling-items.csv` for the stricter audited list of skilling-related items.

The JSON versions contain the same rows and are easier for programs that prefer structured data.

## What does “representative item” mean?

OSRS often gives one underlying item several technical IDs. A potion can have dose states, equipment can have charge or degradation states, and items can have noted or placeholder versions. The ID map records those exact IDs but points them to one representative record when the difference is only a temporary state.

Meaningful permanent differences stay separate. Examples include achievement-diary tiers, distinct Godsword shards, completed assemblies, grimy versus clean herbs, raw versus cooked/burnt foods, and physical ornament kits.

## How should I treat region and stage?

They are useful classifications, not official facts supplied by Jagex.

Regions are inferred from acquisition evidence. If an item can be obtained from a shop in Asgarnia and as an NPC drop in Morytania, both can appear. `Gielinor` means a broad/global source or a source that cannot be narrowed safely.

Game stage estimates the earliest practical self-sufficient route. It is not based on Grand Exchange price.

## How should I treat rarity?

The rarity column is a custom rules-based grouping used to make large item sets easier to sort. It does not mean the item has that official drop rarity and it should not be substituted for an exact drop rate.

## Can I trust every row?

The export passed structural validation and equipment cross-checking, but OSRS changes and source data can contain gaps or disagreements. Use the linked Wiki page and acquisition evidence when a decision needs exact verification. See `VALIDATION.md` for known exceptions.
