# Agent profile schema

File: `agents/<slug>.json`. Facts only — there is deliberately no rating
or opinion field.

| Field | Type | Notes |
|---|---|---|
| `slug` | string | Must equal the filename (without `.json`); lowercase alphanumerics and dashes only; must match `model.Slugify` of the leaderboard entry's `agent` field for the soft-link to leaderboard data to work. |
| `name` | string | Display name. |
| `category` | enum | `warehouse-native \| bi-tool \| notebook \| general-agent \| text-to-sql \| ide` |
| `byoModel` | bool | Bring-your-own LLM (vs. a fixed/bundled model). |
| `models` | enum list (optional) | Which LLM(s) the agent runs on: `byo` (bring-your-own / any) · `claude` · `openai` · `gemini` · `llama` · `mistral` · `fixed` (vendor-managed, model not publicly selectable). Omit if unknown rather than guessing. |
| `interactiveCharts` | bool | Produces interactive charts, not just tables/text. |
| `transparentLoop` | bool | Shows its reasoning/tool-call loop, not just a final answer. |
| `logs` | bool | Exposes query/run logs to the user. |
| `builtInEvals` | bool | Ships built-in evaluation/scoring tooling. |
| `contextSupport` | enum | `brings-own \| connects-external \| raw-sql-only` — how it gets business context (own semantic layer vs. connects to an external one vs. none). |
| `pricing` | string | Free text, e.g. `"$30/seat"`, `"included with Snowflake"`. Cite a public source for disputable pricing. |
| `vendorLockIn` | enum | `open \| partial \| proprietary` |
| `vendorLockInNote` | string (optional) | One-line qualifier, e.g. `"semantics to import"`. |
| `homepage` | string (optional) | Product homepage URL. |
| `docs` | string (optional) | Documentation URL. |
| `source` | string (optional) | Public doc URL backing a disputable fact (pricing, lock-in). |

Validation (enforced at API boot, fail-fast): `slug` non-empty/URL-safe and
unique within the catalog; `category`, `contextSupport`, `vendorLockIn` must
be within the enums above; every `models` value (if present) must be within
its enum; `name` required. A profile need not have a
benchmarked leaderboard entry, and a leaderboard entry need not have a
profile — the link is soft, by slug.
