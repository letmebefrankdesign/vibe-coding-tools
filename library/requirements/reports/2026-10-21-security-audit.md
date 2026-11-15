# Security audit - 2026-10-21 - feat/site-compliance-stinger

## Executive summary

- Scope: new `plugins/wasp-nest-core/skills/site-compliance-stinger/` (SKILL.md, README, 6 guides, REFERENCE.md, 5 templates, distilled research, `scripts/compliance-scan.mjs`); new `agents/site-compliance-wasp-drone.md` with `cursor-agents/` and `codex-agents/` projections; registration edits to `pest-controller-suit/SKILL.md`, its new guide, `plugin.json`, `.cursor-plugin/plugin.json`, both `PLUGIN-CATALOG.md` files, `README.md`, `seo-aeo-stinger/SKILL.md`. 27 files. The raw research archive is untracked and excluded from commit.
- Coverage: REDUCED COVERAGE. The branch adds documentation, templates and one dependency-free Node CLI script; it contains no SvelteKit routes, database schema, auth, payments, webhooks or deployment configuration, so those surfaces were checked for presence only. The CLI script was reviewed by hand line by line.
- Findings: 0 Critical, 0 High, 0 Medium, 2 Low
- Ship Gate status: cleared to proceed to quality-stinger

## Surface coverage checklist

### SvelteKit attack surface
None detected. The branch adds no SvelteKit code.

### Authorization and tenancy (Drizzle / Neon)
None detected. No schema, queries or endpoints.

### Secrets and environment
None detected. Sweeps for secret-shaped literals (`supersecret|changeme|password123|your-secret-key|test-secret`), API keys, bearer tokens, `sk_live/sk_test`, GitHub and Slack tokens, HighLevel private tokens (`pit-`) and client tracking or location IDs returned no hits. Templates use `{placeholder}` contact details only; no real emails or phone numbers.

### Webhooks and third-party intake
None detected. No handlers. The scan script only makes outbound GET requests to the base URL the operator passes.

### Dependencies and supply chain
None detected. No `package.json`; the script imports only `node:fs` (dynamic) and uses built-in `fetch`.

### Headers and transport
None detected. Not applicable to the changed files.

### AI-generated code patterns
Two Low findings in the CLI script (below). No hardcoded credentials, no hallucinated packages, no `eval`, `new Function`, `child_process` or shell execution (the two `exec` hits are `RegExp.prototype.exec`).

### PII and logging hygiene
None detected. The script prints and optionally writes scan findings (page paths and short page-text excerpts); it collects no user data.

## Findings detail

### [LOW] Untrusted page text printed to the terminal

- **Location:** `plugins/wasp-nest-core/skills/site-compliance-stinger/scripts/compliance-scan.mjs:169`
- **Surface:** AI-generated code patterns
- **Description:** finding details include excerpts of the scanned page's text. A hostile page could include terminal control sequences that the operator's terminal would interpret.
- **Evidence:** `console.log(\`  ${f.path}  ${f.detail}\`)`
- **Remediation:** control characters are stripped before printing: `f.detail.replace(/[\u0000-\u001f\u007f-\u009f]/g, '')`.
- **Status:** fixed in this session

### [LOW] Regex-based HTML parsing on large pages

- **Location:** `plugins/wasp-nest-core/skills/site-compliance-stinger/scripts/compliance-scan.mjs:112`
- **Surface:** AI-generated code patterns
- **Description:** `/<(a|button)\b([^>]*)>([\s\S]*?)<\/\1>/gi` can backtrack heavily on very large pages with unclosed tags, slowing the operator's own run. Not remotely exploitable; the tool runs locally against sites the operator chooses.
- **Evidence:** `for (const mm of body.matchAll(/<(a|button)\b([^>]*)>([\s\S]*?)<\/\1>/gi))`
- **Remediation:** accepted. The header comment already states HTML is parsed with regular expressions and results are approximate.
- **Status:** documented for follow-up

## Remediation summary

| Severity | Count | Fixed this session | Documented only |
|---|---|---|---|
| Critical | 0 | 0 | 0 |
| High | 0 | 0 | 0 |
| Medium | 0 | 0 | 0 |
| Low | 2 | 1 | 1 |

## Re-evaluation

N/A - no Medium-or-above findings required fixes. After the Low fix, `node --check` passed and the script was re-run against a production build (2 pages, expected results).

## Next step

Cleared to invoke quality-stinger.
