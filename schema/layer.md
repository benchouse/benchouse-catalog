# Context/semantic layer profile schema

File: `layers/<slug>.json`. Facts only — there is deliberately no rating or
opinion field.

| Field | Type | Notes |
|---|---|---|
| `slug` | string | Must equal the filename (without `.json`); lowercase alphanumerics and dashes only; must match `model.Slugify` of the leaderboard entry's `semanticLayer` field for the soft-link to leaderboard data to work. |
| `name` | string | Display name. |
| `type` | enum | `metrics-layer \| semantic-model \| ontology \| ai-rules \| none` — the raw-SQL layer is `type: none`. |
| `warehousesSupported` | string[] (optional) | Which warehouses the layer supports, e.g. `["postgres", "snowflake", "bigquery"]`. |
| `openSource` | bool | Whether the layer's definition tooling is open source. |
| `portable` | bool | Whether definitions can move between warehouses/vendors without a rewrite. |
| `authoring` | string | How definitions are authored, e.g. `"YAML data models"`, `"n/a"` for none. |
| `pricing` | string | Free text. Cite a public source for disputable pricing. |
| `homepage` | string (optional) | Product homepage URL. |
| `docs` | string (optional) | Documentation URL. |
| `source` | string (optional) | Public doc URL backing a disputable fact. |

Validation (enforced at API boot, fail-fast): `slug` non-empty/URL-safe and
unique within the catalog; `type` must be within the enum above; `name`
required. A profile need not have a benchmarked leaderboard entry, and a
leaderboard entry need not have a profile — the link is soft, by slug.
