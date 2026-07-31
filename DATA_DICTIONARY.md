# Data Dictionary

## Shared concepts

| Field | Meaning |
| --- | --- |
| `osrs_item_id` | The representative OSRS item ID used for the main item record. |
| `name` | Clean display name for the representative item. |
| `game_stage` | Custom progression estimate: Early Game, Mid Game, Late Game, or Endgame. |
| `rules_based_rarity` | Custom sorting category. Not an official OSRS rarity or drop rate. |
| `regions` | ` | `-separated regions detected from acquisition evidence. |
| `skills` | ` | `-separated skills supported by audited classification evidence. |
| `tags` | Broad derived item roles such as skilling or quest-requirement association. |
| `wiki_page` | OSRS Wiki page title used for lookup and evidence. |
| `acquisition_evidence` | Semicolon-separated source evidence such as `spawn=`, `shop=`, `provider=`, `drop=`, `production=`, and `location=`. |

## `osrs-item-id-map`

| Field | Meaning |
| --- | --- |
| `exact_osrs_item_id` | Exact cache item ID. |
| `exact_osrs_item_name` | Display name for that exact ID. |
| `representative_osrs_item_id` | Main item record to which the exact ID maps. |
| `representative_item_name` | Name of the representative item. |
| `is_representative_item_id` | Whether this exact ID is itself the representative ID. |
| `is_noted` | Exact ID is a noted state. |
| `is_placeholder` | Exact ID is a bank-placeholder state. |
| `is_applied_ornament` | Exact ID is an applied cosmetic state rather than a physical kit. |
| `is_fullness_state` | Exact ID differs only by container fullness. |
| `mapping_method` | Rule that selected the representative ID. |

## `osrs-equipment`

Identity and classification fields are followed by:

| Field group | Meaning |
| --- | --- |
| `equipment_slot`, `is_weapon`, `is_two_handed` | Equipability metadata. |
| `weapon_category` | Wiki combat-style category, such as Slash Sword. |
| `attack_style_names` | Human-readable attack option names separated by ` | `. |
| `attack_style_details` | Each option with attack type and training style. |
| `weapon_metadata_method` | Whether weapon metadata matched the exact ID or a documented fallback. |
| `attack_speed_ticks`, `attack_range_tiles` | Combat timing/range metadata when available. |
| `attack_*` | Stab, slash, crush, magic, and ranged attack bonuses. |
| `defence_*` | Stab, slash, crush, magic, and ranged defence bonuses. |
| `melee_strength`, `ranged_strength`, `magic_damage_percent`, `prayer_bonus` | Other equipment bonuses. |
| `bonus_crosscheck` | RuneLite/Wiki comparison status. |
| `bonus_crosscheck_details` | Declared differences or unavailable comparison details. |
| `wiki_variant`, `wiki_url`, `runelite_stats_url` | Exact source references. |
| `source_snapshot_utc`, `data_generated_utc` | Source retrieval and output-generation timestamps. |

Blank numeric fields mean the source did not supply a comparable value. Zero means the source explicitly reported zero.

## `osrs-skilling-items`

`inclusion_reasons` can contain:

- `SKILL_TOOL_OR_RESOURCE`: directly used tool or resource.
- `SKILL_INPUT`: audited input consumed by a player skilling recipe.
- `SKILL_OUTPUT`: audited output created by a player through a skill.
- `SLAYER_MASTER_TASK_SUPPLY`: exact item sold by a Slayer master for carrying out Slayer tasks.

An item dropped by a Slayer monster is not treated as skilling merely because of that drop source. Craftable combat equipment can qualify as a skilling output.
