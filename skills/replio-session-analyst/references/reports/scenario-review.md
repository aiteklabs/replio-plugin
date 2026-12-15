# Scenario review

For "which persona needs a look", "is Marta too hard", "why does everyone
struggle with the refund scenario". The output is a review flag with its
sample size, never a verdict on the persona.

## Steps

1. `list_sessions` over 30 days (or the user's period, up to 90), paged to
   the end.
2. Group analyzed non-expert sessions by `persona_name`. Per persona:
   sessions, distinct trainees, share with `is_incomplete: true`, evidence
   distribution (high, medium, low), outcomes (`conversation_outcome`).
3. Flag a persona when, with at least 5 analyzed sessions from at least 2
   trainees, one of these holds: half or more of its sessions end
   `not_interested`; half or more of its sessions are incomplete or low
   evidence; its share of `not_interested` is twice the project's.
4. For a flagged persona, open three sessions with `get_session`, from
   different trainees when possible, and read the summaries and the
   improvements: do they describe the same obstacle?

## The review

- **Per persona** (all of them, by session count): sessions, trainees,
  outcomes, incomplete, evidence distribution.
- **Flags**: the personas that met a threshold, each with the numbers that
  triggered it and the sample size.
- **What the opened sessions say**: the common obstacle in the summaries,
  quoted from `get_session`, or "no common pattern".
- **Ask before acting**: a flag is a reason for the manager to open two or
  three sessions themselves. Suggest that, with the session dates, before
  any change to the persona.
- **If the manager confirms**, point at

  [../persona-fix-map.md](../persona-fix-map.md) for the change that matches

  the obstacle (difficulty, objections, knowledge, language, hidden details).

## Why the numbers alone are not enough

Short sessions and lost conversations also come from disconnects, abandoned
attempts and trainees' first tries. A persona can be exactly as hard as
intended. The review says where to look; the manager decides. The average
score per persona is on the Replio dashboard: the connector gives outcomes
and notes, not scores.
