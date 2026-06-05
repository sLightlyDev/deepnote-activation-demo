# Metrics & terms glossary

Companion to `activation_definition.md`. Loaded as context so the agent uses
*our* vocabulary, not generic definitions.

## Events (Snowflake `EVENTS` table)
| event_name | meaning |
|---|---|
| `signup` | account created (fires once per user) |
| `project_created` | user created their first/any project |
| `teammate_invited` | user sent a teammate invite (≥1) |
| `query_run` | user executed a query |
| `page_view` | UI navigation; high-volume telemetry, **not** an activation signal |

`properties` is a JSON/VARIANT blob (e.g. `query_run` → `rows_returned`).

## Dimensions (cohort table)
| column | values |
|---|---|
| `experiment_arm` | `control` (current onboarding) · `onboarding_v2` (new experiment) |
| `acquisition_channel` | `paid_social`, `seo`, `referral`, `direct` (after normalization) |
| `plan_tier` | `free`, `pro`, `enterprise` |
| `region` | `North America`, `EMEA`, `APAC`, `LATAM` |

## Traffic temperature
- **Cold** = `paid_social`, `seo` — low intent, no prior relationship.
- **Warm** = `referral`, `direct` — high intent, arrive ready to set up a workspace.

Cold traffic is more sensitive to onboarding friction: extra steps before a value
moment cause cold users to churn at much higher rates than warm users.

## Cohorting
Users are bucketed into 7-day signup cohorts. "Last week" = the most recent cohort
whose 7-day activation window is fully complete.
