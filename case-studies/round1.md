# Round1 — Engineering case study

> Product in active development. Last verified release evidence: 29 December 2026. Audio-assisted analysis is a limited beta, not a validated replacement for manual scouting.

## Problem

Football technical teams need to collect match events, monitor training load and prepare reports without losing information when field connectivity is unreliable. The product is being shaped through feedback from a performance-analysis stakeholder.

## Technical decisions

| Problem | Approach | Evidence |
|---|---|---|
| Intermittent connectivity | Durable local queue, replay and explicit synchronization before match closure | [Queue implementation](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/src/lib/durableMatchQueue.ts), [browser test](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/tests/durable_queue_browser.mjs) |
| Multiple match observers | Database-side closure and synchronization checks | [Database migration](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/supabase/migrations/20261228000000_scout_observer_sync.sql) |
| Training load | Deterministic calculation from perceived exertion and duration, with response coverage | [Metrics implementation](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/src/features/load/loadMetrics.ts), [tests](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/src/features/load/loadMetrics.test.ts) |
| Audio-assisted capture | Local speech recognition; human confirmation before generating an independent report | [Voice roadmap and limitations](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/docs/ROUND1-VOICE-ROADMAP.md), [browser test](https://github.com/luizhenriqmatos/ScoutingHouse/blob/7f6c939e7ef777f7a3c1129d821b555e2e7fca42/tests/voice_browser.mjs) |

**Stack:** React, TypeScript, Vite, Supabase/PostgreSQL, IndexedDB, Vercel and GitHub Actions.

## Verification

- [Live product](https://round1scout.vercel.app/)
- [Release source](https://github.com/luizhenriqmatos/ScoutingHouse/tree/7f6c939e7ef777f7a3c1129d821b555e2e7fca42)
- [Passing release CI run](https://github.com/luizhenriqmatos/ScoutingHouse/actions/runs/52575199647)

Passing automated checks do not establish field accuracy, universal device compatibility, or commercial adoption. Mobile devices, extended recordings, field interruptions and transcription accuracy still require validation. The beta does not automatically modify official match statistics.

## Contribution and learning

My involvement includes stakeholder discovery, product direction, prioritization, workflow testing and release decisions. AI-assisted development supports implementation and verification. I am strengthening the engineering fundamentals behind these decisions so I can explain, reproduce and maintain the system.

The next goals are a reproducible field validation protocol, clearer evidence of reliability under realistic conditions, and a measured comparison with the manual workflow.

## Follow-up engineering improvements (candidate)

A separate reviewed candidate improves audio-processing stage feedback and safe cancellation, detects inconsistent paginated reads and exports the complete local human-review CSV. The [PR #11](https://github.com/luizhenriqmatos/ScoutingHouse/pull/11) and [passing CI](https://github.com/luizhenriqmatos/ScoutingHouse/actions/runs/52592673152) are evidence of development and automated verification, not deployment to production or full field validation.
