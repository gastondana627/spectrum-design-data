---
"@adobe/design-data-wasm": patch
---

Sort `resolve_dataset` groups with a `BTreeMap` so `design-data export` output order is
deterministic across runs. Relates to #1693.
