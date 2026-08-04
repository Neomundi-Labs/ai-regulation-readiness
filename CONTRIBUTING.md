# Contributing

Contributions that improve accuracy, add well-sourced obligations, or add maintained
open-source tools are welcome.

## Adding or updating an obligation
Add an object to `data/obligations.json` with these fields:

- `id`, `jurisdiction`, `law`, `citation`
- `status` — one of `in_force`, `upcoming`, `superseded_historical`
- `effective_date`, `applies_to`
- `obligation` — plain English, 1-2 sentences
- `testable_behavior` — a checkable behavior
- `example_prompt`, `compliant_response`, `violating_response`
- `source_url` — prefer a **primary** source (EUR-Lex, leginfo.legislature.ca.gov, leg.colorado.gov)
- `confidence` — `high` / `medium` / `low`

Then regenerate the CSV so the two stay in sync.

## Ground rules
- **Cite a primary source.** No unsourced obligations.
- **Never claim compliance.** Keep the framing "readiness / investigate / learn."
- **Mark status honestly** — flag superseded, upcoming, or uncertain items.
- **No legal advice.** Descriptions only.
