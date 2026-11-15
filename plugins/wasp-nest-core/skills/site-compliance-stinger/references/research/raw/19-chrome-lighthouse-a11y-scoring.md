# chrome-lighthouse-a11y-scoring

- URL: https://developer.chrome.com/docs/lighthouse/accessibility/scoring
- Fetched: 2026-10-19
- Source type: Official tool documentation (Chrome)
- Published: 2025-10-22

## Extracted notes
- Score is "a weighted average of all accessibility audits"; pass/fail per audit, weights 3 to 10 from axe impact.
- Manual audits do not affect the score, so 100 is not proof of accessibility.
- Manual checks listed: custom controls have ARIA roles and labels; no trapped focus; controls keyboard-focusable; purpose and state indicated; logical tab order; focus moved to new content; offscreen content hidden; landmarks; visual order follows DOM order.
