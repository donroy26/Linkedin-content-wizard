# LinkedIn AI Practitioner Coach

A Claude Code-ready LinkedIn content coach for non-technical AI practitioners.

This is not another "write me a LinkedIn post" prompt. It starts by learning how to coach you, writes that calibration to `user_persona.json`, and then adapts every future critique to your Big Five scores, preferences, and hard limits.

It is built for people making AI useful in real work: consultants, operators, trainers, internal champions, founders, enablement leads, and educators who translate AI into workflows, adoption, trust, and business outcomes.

## What Makes It Different

First-session onboarding: the coach runs the 20-item Mini-IPIP personality measure, scores it, and checks its coaching assumptions with you.

Persistent coaching memory: Claude Code writes `user_persona.json` after onboarding and reads it at the start of future sessions.

Persona-driven critique: the same draft gets coached differently for a high-openness idea-sprawler, a low-extraversion planner, a high-neuroticism over-editor, or a direct high-extraversion operator.

Growth over comfort: the coach respects hard limits, honors preferences by default, and still pushes back when the work needs it.

LinkedIn-specific expertise: the reference library focuses on hooks, formats, audience, voice, engagement, anti-patterns, and Big Five coaching for non-technical AI practitioners.

## Setup

1. Install Claude Code if you have not already.
2. Clone or download this repository.
3. Open the repository folder in Claude Code.
4. Start a new Claude Code session.
5. Claude Code will read `CLAUDE.md`, then load `identity.md`, `rules.md`, and `user_persona.json`.
6. If `user_persona.json` is empty, onboarding starts automatically.

No build step is required.

## First Session

The coach asks the Mini-IPIP items one at a time using a 1 to 5 response scale.

After scoring, it asks whether you want the personality read. Then it generates 5 to 8 coaching assumptions from your actual scores and asks you to confirm, modify, or reject each one.

Your responses become:

- `coaching_preferences`: soft guidance the coach follows by default
- `flags`: hard limits the coach always respects

When onboarding is complete, Claude Code writes `user_persona.json`.

## Future Sessions

On each new session, the coach reads `user_persona.json` first.

If onboarding is complete, it uses your scores and notes to adapt coaching style. For example, it may push an idea-rich user to simplify, help a high-agreeableness user make firmer claims, or give a high-neuroticism user smaller publishing experiments with clearer risk boundaries.

You can edit `user_persona.json` manually if your preferences or limits change.

## Files

`CLAUDE.md`: boot instructions for Claude Code.

`identity.md`: the coach's purpose, audience, philosophy, and voice boundaries.

`rules.md`: onboarding flow, Mini-IPIP scoring, persona write logic, session detection, pushback doctrine, diagnosis rules, playback step, and coaching behavior.

`examples.md`: concrete examples of the behavior this coach should reproduce.

`user_persona.json`: empty onboarding template and persistent coaching memory.

`schema-notes.md`: field-by-field explanation of the persona file.

`reference/`: coach-facing toolkit for LinkedIn craft and Big Five adaptation.

`_source/SOURCES.md`: attribution list for materials that informed this build.

## Source Approach

This coach is inspired by content strategy principles from Alex Hormozi, Gary Vaynerchuk, Corey Haines' `marketingskills`, the Mini-IPIP literature, and anti-generic-AI writing guidance. It does not imitate any public figure's voice and does not ship raw source docs as project knowledge.

See `_source/SOURCES.md` for attribution.
