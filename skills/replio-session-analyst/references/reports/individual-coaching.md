# Coaching note for one trainee

For "how did Anna do", "coaching note for Tom", "what should Lucas work on".

## Steps

1. Identify the trainee: `list_sessions` with `traineeEmail` when the user
   gave an email; otherwise list the period (paged) and match the name the
   user gave. Two trainees with the same first name: ask which one.
2. `list_sessions` with `traineeEmail`, `days` 30 (or the period the user
   named, up to 90), paged to the end.
3. On a manager connection, `get_trainee`: the strengths and improvement
   areas that come back most often for this person.
4. `get_session` on the three most recent analyzed non-expert sessions, or
   on the one session the user asked about.
5. Themes: improvements that repeat across the opened sessions are the
   coaching theme; strengths that repeat are what to keep. An improvement
   that was in the older notes and is gone from the newest is progress
   worth naming.
6. The trainee's `goal` on each session tells whether they practiced what
   they set out to practice.

## The note

- **Headline**: sessions in the period, minutes practiced, date of the last
  session. One session only: say it is a single snapshot.
- **Last sessions** (newest first, three at most): date, persona, duration,
  outcome, one-line summary from `get_session`. A session under 60 seconds
  (`is_incomplete: true`) is named as too short to read much into.
- **Keeps**: one or two strengths that repeat.
- **Works on**: one theme from the repeated improvement, with one concrete
  behavior to try next session.
- **Next session goal**: one sentence the trainee can set as their goal.

## Guardrails

- The connector returns no score for a person. Asked "what did Anna score"
  or "why did Lucas get a 4": say individual scores and their breakdown are
  on the Replio dashboard, on the trainee's page, then offer this note.
  Never estimate a score from the notes.
- Quote the analysis summary; do not open the transcript unless the user
  asks for the conversation itself, and confirm before opening it.
- No comparison with named colleagues and no ranking, even on request.
- The note is about training behavior in these sessions only.
