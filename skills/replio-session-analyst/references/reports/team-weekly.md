# Team report over a period

For "how is the training going", "weekly report", "did the team train this
week". Default period: the last 7 days; use the period the user named, up to
90 days.

## Steps

1. `list_projects` if no project is in context; ask which one when several
   match.
2. `get_project_kpis`: the project totals since the start. Keep the team
   average and the progression line for context.
3. `get_recent_activity` with `days` set to the period (max 30; for a longer
   period skip this step): sessions and team average over the period, and
   who trained with their number of sessions.
4. `list_sessions` with the same `days`, paged with `nextCursor` until
   `hasMore` is false. This is the source of every count in the report:
   sessions, minutes, incomplete sessions, outcomes.
5. On a manager connection, `get_project_report`: team skill averages, and
   for each skill how many people are still under its target.
6. Open at most five sessions with `get_session`, the most recent analyzed
   ones across different trainees, and note the improvements that repeat.
   Do not open every session.

## The report

- **Headline**: sessions this period, trainees who trained, team average for
  the period from `get_recent_activity`, compared with the project average
  from `get_project_kpis`.
- **Team skills** (manager connections): the strongest and the weakest team
  skill from `get_project_report`, and how many people are under target on
  the weakest one. A count, never names.
- **Participation** (alphabetical): per trainee, sessions, completed
  sessions, minutes practiced, last session date. Activity only, no number
  that grades the person.
- **Who did not train**: trainees with zero sessions do not exist as rows in
  `get_recent_activity`, so the report says "among trainees who trained"
  unless `list_project_trainees` gave the roster.
- **Themes** (at most three): improvements that repeat in the opened
  sessions, a persona where sessions end early or badly (hand over to the
  scenario review), an outcomes trend.
- **Next step**: one action for the manager.

## Guardrails

- The connector returns scores for the team only. When the user wants a
  person's score, say it is on the Replio dashboard (trainee page, CSV
  export) and offer that person's coaching notes instead.
- Never grade, score or rank people yourself from the notes, the outcomes
  or the session counts, and do not label anyone as "worst" or "best".
- One session is not a trend: say so when a trainee has a single session.
