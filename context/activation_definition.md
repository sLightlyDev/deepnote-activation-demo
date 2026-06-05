# Activation — metric definition

> Owner: Growth Analytics · Last reviewed: 2026-06 · Source of truth for the
> `is_activated` metric. The product, growth, and data teams all reference this
> file. Do not change without sign-off from Growth.

## Definition

A user is **activated** when, **within 7 days of their signup**, they have done
**all three** of the following:

1. **Created a project** — at least one `project_created` event.
2. **Invited a teammate** — at least one `teammate_invited` event.
3. **Ran a query** — at least one `query_run` event.

All three conditions must occur in the window `[signup_ts, signup_ts + 7 days]`.

```sql
-- Canonical activation logic. Join events to the cohort table on user_id.
WITH windowed AS (
  SELECT
    c.user_id,
    c.experiment_arm,
    c.acquisition_channel,
    e.event_name,
    e.timestamp,
    c.signup_date
  FROM events e
  JOIN cohort c USING (user_id)
  WHERE e.timestamp >= c.signup_date
    AND e.timestamp <  DATEADD('day', 7, c.signup_date)
)
SELECT
  user_id,
  (COUNT_IF(event_name = 'project_created')  > 0
   AND COUNT_IF(event_name = 'teammate_invited') > 0   -- the non-obvious requirement
   AND COUNT_IF(event_name = 'query_run')      > 0) AS is_activated
FROM windowed
GROUP BY user_id;
```

## Why the teammate invite is required (read this)

Activation is **collaboration-gated on purpose.** Internal cohort analysis showed
that users who invite at least one teammate in their first week retain at
3x the rate of solo users — a single-player project that runs one query does not
predict retention, but a project shared with a teammate does. So "activated"
deliberately means *"set up a workspace a team will keep coming back to,"* not
*"clicked around once."*

Practical consequence: **anything in the onboarding flow that delays or buries the
invite step will move activation, even if every other metric looks healthy.**
A generic "created a project" definition would miss this entirely.

## Segmentation conventions

- **Experiment arm** (`experiment_arm`): `control` = current onboarding;
  `onboarding_v2` = the new onboarding experiment.
- **Acquisition channel** (`acquisition_channel`), normalized to:
  `paid_social`, `seo`, `referral`, `direct`.
  - **Cold traffic** = `paid_social`, `seo` (low intent, no prior relationship).
  - **Warm traffic** = `referral`, `direct` (high intent, arrives ready to set up).
- **Cohort week**: users are bucketed by the ISO week of `signup_date`.
  "Last week" = the most recent fully-matured cohort (every user has a complete
  7-day activation window).

## Notes / gotchas

- Use the **normalized** `acquisition_channel` (run `preprocess_cohort.py` first).
  Raw Slack exports contain variants like `Paid Social`, `paid-social`, `FB/IG`.
- Activation is evaluated **once per user** on their first-7-days window; it is not
  recomputed as users age.
- Raw event volume (e.g. `page_view`) is **not** part of this definition. A dip in
  raw volume does not by itself move activation.
