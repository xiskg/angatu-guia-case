# Architecture — Angatu Guia

```text
Phone (PWA: Astro + React islands)
  │  photo of the box (compressed in browser)
  ▼
Cloudflare Worker (API)
  ├─ Vision identification ──► known title / alias in collection?
  │                              ├─ yes ─► guide ready
  │                              └─ no ──► BoardGameGeek lookup
  │                                          ├─ editions? ask the user
  │                                          └─ insert game into D1
  ├─ Guide generation (first request only)
  │    rulebook discovery ─► source validation ─► PDF/HTML to markdown
  │    ─► structured LLM generation ─► schema validation ─► cache in D1
  └─ Guide chat (answers from the saved guide as context)
```

## Decisions worth noting

- **Validation before generation.** A fetched document is only accepted as a
  rulebook if it demonstrably is that game's rules (title present, rules
  signals, not a catalog page). A wrong manual produces a confident, wrong
  guide — the worst failure mode for this product.
- **Editions are data, not guesses.** Same-title games are presented as
  choices with cover, year, players, and duration. The system only auto-picks
  when there is one clear candidate or the year read from the box breaks the
  tie.
- **Localized titles are first-class.** Brazilian titles and aliases live in
  the catalog next to the original title, so a box printed in Portuguese
  resolves even when the international database has never heard of it.
- **Retries with a budget.** Guide generation retries adaptively inside a
  total time budget — quality mode first, fast mode after — and surfaces a
  clean, honest waiting state instead of spinning forever.
- **Secrets stay server-side.** API tokens live as Worker secrets, never in
  the client bundle or the repository. This case study contains no code,
  credentials, or client-internal documents.
