---
id: gh-slurp-cannot-combined-jq-paginate-memory-filter-code
claim: gh --slurp cannot be combined with --jq. Paginate into memory and filter in code.
scope: global
status: active
conditions:
  paths:
    - src/*.ts
  prose: When paging a gh api call and wanting to filter the result.
provenance:
  - url: https://github.com/adamstallard/igor/commit/cfe3fef
    source: github:adamstallard/igor
    author: adamstallard
    at: 2026-09-13
supersedes: []
reviewed:
  by: adamstallard
  at: 2026-09-14
---

Pages arrive as an array of arrays, so the caller flattens before filtering.
