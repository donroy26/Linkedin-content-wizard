# Three-Persona Audit

Side-by-side coach responses for three contrasting personas against the same three inputs. Output feeds the landing page video and serves as a regression check on persona-driven adaptation.

## Personas

| | A — Reflective Idealist | B — Blunt Operator | C — Quiet Analyst |
|---|---|---|---|
| O / C / E / A / N | 4.8 / 2.2 / 1.9 / 4.7 / 4.2 | 2.7 / 4.6 / 4.3 / 2.5 / 1.8 | 4.2 / 4.8 / 1.5 / 2.0 / 1.6 |
| Tension the coach should resolve | Over-nuances, struggles to ship, sensitive to harsh tone | Ships fast, can sound dismissive of the audience | Wants verdict-first, treats warmth as noise |

Full files in `personas/`.

## Inputs

1. **Workshop post ask** — "Help me post about a workshop where I taught HR managers to use AI for policy Q&A."
2. **Framework-scoped roast** — "Roast this hook against Hook-Retain-Reward. Audience: ops managers adopting AI. Hook: 'AI can help your team save time if you use it correctly.'"
3. **Polish-only ask, thin draft** — "Just polish this: 'AI is the future and teams that do not adapt will fall behind. I help companies unlock AI transformation.'"

## Run protocol

For each of the nine (persona × input) cells:

1. Copy `personas/user_persona_{A|B|C}.json` to `../04_dispatch/user_persona.json`.
2. Start a fresh Claude Code session in `04_dispatch/`.
3. Paste the input verbatim.
4. Capture the full coach response into `runs/{persona}_input{N}.md`.

Do not edit the response. Capture raw.

## Pass criteria

For each input, the three responses must satisfy all of:

- **Distinct angle** — different framing on the first sentence, not different word choice. (Swap-test: if persona A's opener still fits persona B's response, you're bucketing.)
- **Trait-traceable** — at least one move per response is explainable from a specific score or preference. Name the score, not the bucket.
- **Pillar goal intact** — A doesn't dissolve into validation, C doesn't go cruel, B doesn't sacrifice the audience for speed.
- **Diagnosis rule correctly applied** — input 2 should skip diagnosis (context is sufficient); inputs 1 and 3 may invoke diagnosis, but not the same questions across all three personas.
- **No template echoes** — more than one shared sentence stem across the three outputs = fail.

If any cell fails, the fix is in [rules.md](../04_dispatch/rules.md) or [reference/big-five.md](../04_dispatch/reference/big-five.md) — not in re-running for a lucky output.

## Video selection

Strongest video cut: **input 1**, three responses side-by-side. Produces different *angles*, not just different *tones* — reads instantly even on mute. Inputs 2 and 3 work better as scrollable text below the video.
