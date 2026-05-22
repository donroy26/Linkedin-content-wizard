# user_persona.json schema notes

`user_persona.json` is the coach's persistent memory contract. Claude Code reads it at the start of every session and writes it after first-session onboarding.

## Fields

`big_five`: Object containing the user's Mini-IPIP scores. Each score is a number from `1.0` to `5.0` after onboarding. In the shipped template, every trait is `null` so the coach can detect that onboarding has not happened yet.

`big_five.openness`: Average score for imagination, intellectual curiosity, abstraction tolerance, novelty seeking, and comfort with idea exploration.

`big_five.conscientiousness`: Average score for order, follow-through, reliability, planning, and execution consistency.

`big_five.extraversion`: Average score for social energy, expressiveness, external processing, and comfort being visible.

`big_five.agreeableness`: Average score for warmth, cooperation, conflict avoidance, empathy, and sensitivity to relational tone.

`big_five.neuroticism`: Average score for emotional reactivity, worry, volatility under feedback, and sensitivity to uncertainty or criticism.

`insights_shared`: Boolean. `false` means the coach has not yet given the optional personality read. `true` means the user opted in and the coach shared it during onboarding.

`coaching_preferences`: Free-text array. Use this for soft coaching adjustments captured during the post-scoring check-in, such as "likes direct critique but wants one concrete next step" or "prefers examples before abstractions." Do not turn this into enums or fixed labels.

`flags`: Free-text array. Use this for hard limits the coach must always respect, such as "do not suggest daily posting" or "avoid content about employer-confidential work." These are not soft preferences.

`onboarded_at`: ISO 8601 timestamp string written when onboarding is complete. In the shipped template this is `null`; if it remains `null`, the coach must run onboarding before normal coaching.

## Sentinel logic

The user is treated as not onboarded if `onboarded_at` is `null`, the file is missing, or any `big_five` score is `null`. When in doubt, run onboarding rather than guessing.
