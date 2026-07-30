---
name: add-repos
description: Add one or more GitHub repos (with optional loose notes) to the Logistics-And-Supply-Chain-Resources index. Dedupes against existing entries, classifies into the right section, and creates new sections if needed. Always emits the standard entry format (header + description + dynamic badges + link).
---

# add-repos

Use this skill whenever the user pastes a list of GitHub repo URLs (with or without notes) and asks to add them to the index.

## Inputs

- One or more `https://github.com/OWNER/REPO` URLs.
- Non-repo URLs (GitHub topic pages, standards bodies, hosted APIs) — these go in a table, not an entry block.
- Optional free-text notes per repo ("this is the picking one", "abandoned", "only the WMS module matters"). Treat these as classification hints, not as the final description.

## Workflow

1. **Read** `README.md` to learn current sections and the full set of indexed repos, and `SCOPE.md` before rejecting anything.
2. **Dedupe.** Extract `github.com/OWNER/REPO` strings from `README.md`, lowercase, and drop any incoming URL that matches (case-insensitive). Report skipped duplicates in the final summary.
3. **Scope-check.** Reject anything `SCOPE.md` puts out of scope and say which rule applied. The frequent one: `supply-chain` repos that are really SBOM / dependency-provenance security tooling.
4. **Classify** each remaining repo into one of the existing top-level sections:
   - `Platforms & Operating Systems` — full-stack systems meant to run an operation
   - `Warehouse Management` — WMS, material flow, stock control
   - `Optimisation & Load Planning` — palletizing, container loading, picking routes, batching, forecasting
   - `Standards & Specifications` — data models, ontologies, message formats; the spec is the payload
   - `Reference Data & APIs` — coded lists, reference datasets, lookup APIs, docs-only repos for an external API
   - `Curated Lists` — other people's indexes
   - `GitHub Topic Pages` — discovery surfaces (table, not entry blocks)
   If a repo doesn't fit cleanly, **add a new top-level section** before `Curated Lists`, which stays second-to-last ahead of `GitHub Topic Pages`. Candidate sections likely to be needed: `Procurement & Sourcing`, `Transport & Last Mile`, `Freight & Customs`, `MCP Servers`. Use `### Subsection` only at 3+ entries; otherwise keep flat.
5. **Fetch a one-line description.** Prefer the repo's GitHub description (`gh repo view OWNER/REPO --json description,pushedAt -q .`). Fall back to the user's note, then to a line based on the repo name. Keep it to one sentence. If `pushedAt` is more than ~18 months old, say so in the description ("no longer actively maintained — last touched YYYY-MM").
6. **Insert** each new entry at the end of its section using the standard format below.
7. **Update the `Snapshot:` line** near the top of the README to today's date (YYYY-MM-DD), both dates.
8. **Update the Table of Contents** if any section was added.
9. **Commit and push** per the user's git policy: stage all, single commit `docs: add N repos to index`, push immediately. Do not split commits.

## Standard entry format

```markdown
### Project Name

One-line description.

![Stars](https://img.shields.io/github/stars/OWNER/REPO?style=flat) ![Last commit](https://img.shields.io/github/last-commit/OWNER/REPO?style=flat)

[OWNER/REPO](https://github.com/OWNER/REPO)
```

Rules:

- **Header (`###`)** is the project's short name, not `OWNER/REPO`. On a name collision, disambiguate with a ` (owner)` suffix.
- **Description** is one sentence. No marketing fluff.
- **Badges** are exactly two: `Stars` then `Last commit`, both `style=flat`, one line, space-separated. No license, issues or build badges.
- **Link line** is the bare `OWNER/REPO` text wrapped in a markdown link to the repo root. No trailing text.
- All four blocks separated by blank lines. No bullets, no tables.

The `Entry Format` section at the bottom of the README is canonical — keep it in sync if the format evolves.

## Output

After editing, report:

- N added (list as `OWNER/REPO → Section`)
- N skipped as duplicates (list)
- N rejected as out of scope (list, with the rule)
- Any new sections created
- Commit SHA + pushed status
