# Validation Report

Snapshot: **2026-07-31**  
Status: **PASS WITH DECLARED EXCEPTIONS**

## Structural checks

- 9,158 unique representative item records.
- 27,569 exact OSRS item-ID mappings.
- Every exact ID map row points to an existing representative record.
- 5,703 exact equipable item-ID records.
- 2,948 representative items have one or more exact equipment records.
- 1,623 exact weapon IDs have attack-style names and details.
- 1,272 items meet the audited skilling inclusion policy.
- CSV and JSON row counts agree.
- No player data, credentials, telemetry, executable, installer, or image assets are included.
- No project/plugin branding is included in the public files.

## Equipment cross-check

RuneLite exact-ID statistics are the primary numeric bonus source. Overlapping values were compared with OSRS Wiki structured equipment data.

- 5,386 comparable exact-ID rows matched.
- 2 rows have declared source differences:
  - Steel warhammer (`1339`): melee strength RuneLite `16`, Wiki `18`.
  - Keris partisan of amascut (`30891`): RuneLite stab/strength `0/0`, Wiki `108/67`.
- 315 exact Wiki equipment rows did not expose a complete comparable numeric bonus set; RuneLite values remain present where available.

Differences are retained in `bonus_crosscheck` and `bonus_crosscheck_details`; they are not hidden or averaged.

## Validation limits

Structural validation confirms references, types, counts, and source consistency. It does not prove that every derived region or progression-stage decision is perfect. Acquisition evidence and Wiki links are included specifically so disputed classifications can be reviewed and corrected.

## Recommended use

- Safe for exploration, spreadsheet analysis, community review, and as an input to tools that tolerate a versioned snapshot.
- For high-stakes or exact gameplay decisions, verify the linked current Wiki page and current game data.
- Consumers should pin the snapshot date and schema version instead of assuming future snapshots are identical.
