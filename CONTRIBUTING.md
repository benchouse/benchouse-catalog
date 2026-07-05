# Contributing

This repo holds the capability profiles rendered at benchouse.ai/frameworks
and benchouse.ai/layers. Add or fix a profile by PR.

- **Facts only.** The schema has no rating, color, or opinion field by
  design — see `schema/framework.md` and `schema/layer.md` for the full
  field reference. If a field you want to add is subjective, it doesn't
  belong here.
- **Cite a public source** for any disputable fact — pricing and vendor
  lock-in especially — in the `source` field or the PR description.
- Adding a new product: create `frameworks/<slug>.json` or
  `layers/<slug>.json`. The product does not need to be benchmarked yet —
  non-benchmarked profiles render "not yet benchmarked" on the site, which
  is the honest version of a reference table's "?" row.
- Fixing an existing profile: edit the file directly; explain what changed
  and why (with a source) in the PR.
- Benchouse reviews and merges every PR before it goes live; git history is
  the provenance record for every fact on the site.
