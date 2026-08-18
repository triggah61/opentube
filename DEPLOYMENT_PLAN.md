# OpenTube Prototype Deployment Plan

**Status:** Prototype plan  
**Version:** 0.1  
**Date:** 2026-08-18

## 1. Goal

Build and deploy a usable OpenTube web prototype that demonstrates the core video experience and the project’s differentiated reward system:

- browse a personalized feed;
- search and open a watch page;
- upload and publish a video;
- react, comment, and follow creators;
- see transparent reward explanations;
- earn non-transferable participation points; and
- review creator and user balances.

The prototype is an OpenTube product inspired by familiar video-platform interaction patterns. It should not copy YouTube branding, logos, proprietary assets, exact visual styling, or page-by-page trade dress.

## 2. Prototype boundary

### Included in v0

- responsive web app for desktop and mobile browsers;
- authentication and profiles;
- video metadata and upload records;
- object storage for prototype media;
- video playback with poster images;
- home feed, subscriptions/following feed, search results, and watch page;
- reactions, comments, follows, and watch progress;
- points ledger with pending and verified balances;
- reward explanation panel;
- creator upload dashboard;
- basic moderation queue;
- feature-flagged ranking algorithm;
- audit-friendly event records; and
- error monitoring and basic analytics.

### Explicitly excluded from v0

- transferable cryptocurrency;
- Solana token or smart contract;
- cross-chain bridges;
- real-money advertising purchases;
- algorithmic proof that a user is human;
- unrestricted public uploads without moderation controls;
- native desktop or mobile apps; and
- decentralized storage or a new blockchain.

## 3. Product surfaces

### 3.1 App shell

The shell uses recognizable video-platform conventions while remaining visually distinct:

- compact top bar with OpenTube identity, search, create/upload, points balance, and account menu;
- collapsible left navigation on desktop;
- bottom navigation on mobile;
- content-first responsive grid;
- persistent but non-intrusive reward status;
- keyboard-accessible controls and visible focus states.

### 3.2 Home feed

The home surface contains:

- topic chips or filters;
- video cards with thumbnail, title, creator, duration, views, and reward eligibility status;
- a clear distinction between recommended, following, and sponsored content;
- exploration slots for new creators; and
- a “why this was recommended” explanation.

The first ranking version should be deterministic and inspectable:

```text
score = relevance
      + freshness
      + creator_diversity
      + exploration
      - repetition
      - safety_risk
```

No reward should be attached to ranking position alone.

### 3.3 Watch page

The watch page contains:

- video player and playback state;
- title, creator, follow control, and metadata;
- reaction and share controls;
- points/reward explanation;
- comments and moderation actions;
- related videos; and
- report and accessibility controls.

The reward panel should explain what is pending, what is verified, why a reward was limited, and how to appeal. Avoid presenting an unverified estimate as money.

### 3.4 Creator studio

Creators need:

- upload flow;
- title, description, thumbnail, captions, and visibility settings;
- processing status;
- content and safety declarations;
- views, retention, reactions, and points earned;
- pending versus verified balances; and
- moderation or copyright notices.

### 3.5 Admin and trust console

Operators need a restricted console for:

- moderation queue;
- suspicious-event review;
- account and content flags;
- reward holds;
- appeals;
- audit logs; and
- system health.

Administrative actions require role-based access, reason codes, and immutable audit entries.

## 4. Recommended technical architecture

```text
Browser clients
      ↓
Web application / API gateway
      ├── Auth and profiles
      ├── Video metadata service
      ├── Feed and search service
      ├── Reward event service
      ├── Moderation service
      └── Admin console
      ↓
PostgreSQL      Object storage + CDN      Queue/workers
      ↓                    ↓                    ↓
Audit/event store       Video files          Transcoding
```

Recommended prototype choices:

- Frontend: React/Next.js or equivalent responsive web stack;
- API: TypeScript service or equivalent typed backend;
- Database: PostgreSQL;
- Media: S3-compatible object storage and CDN;
- Transcoding: queued worker using FFmpeg or managed media processing;
- Search: PostgreSQL full-text search initially, dedicated search later;
- Authentication: managed email/social authentication with secure session handling;
- Observability: structured logs, error tracking, metrics, and uptime checks;
- Deployment: managed web hosting, managed database, object storage, and worker runtime.

The prototype should keep reward and ranking logic in versioned modules rather than burying them inside controllers or UI code.

## 5. Data and reward model

Core entities:

```text
User
CreatorProfile
Video
VideoAsset
WatchEvent
Reaction
Comment
Follow
RewardEvent
RewardSettlement
ModerationCase
AuditEvent
```

The event pipeline is:

```text
client event
  → validation and rate limit
  → provisional event
  → fraud/risk checks
  → pending points
  → verification window
  → verified or rejected settlement
```

For v0, points are database balances and are not transferable, redeemable, or marketed as cryptocurrency. Store an append-only reward journal and derive balances from journal entries so calculations can be audited and corrected without silently editing history.

## 6. Deployment phases

### Phase 1 — Product foundation

**Work:** repository structure, design system, application shell, routing, authentication, database schema, CI, environment management, and privacy baseline.

**Exit criteria:** a user can sign in, navigate the shell, and create a profile in a development environment.

### Phase 2 — Video vertical slice

**Work:** upload metadata, object-storage upload, processing state, poster image, playback, home feed, watch page, and basic search.

**Exit criteria:** an authenticated creator can upload a short test video and another user can discover and play it on desktop and mobile layouts.

### Phase 3 — Social interactions

**Work:** reactions, comments, follows, watch progress, reports, creator pages, and moderation actions.

**Exit criteria:** all mutations are authenticated, rate-limited, auditable, and reversible where appropriate.

### Phase 4 — Points and explanations

**Work:** event schema, pending/verified balances, reward journal, caps, reward explanation UI, daily limits, and operator review.

**Exit criteria:** the system can explain every awarded or withheld point and replay a user’s balance from the journal.

### Phase 5 — Ranking and trust beta

**Work:** versioned deterministic ranking, “why this was recommended,” safety filters, suspicious-pattern detection, appeals, and abuse test fixtures.

**Exit criteria:** seeded bot and collusion scenarios cannot dominate the feed or drain the points budget in test environments.

### Phase 6 — Private alpha

**Work:** invite-only access, synthetic and human test cohorts, performance testing, moderation procedures, incident response, backups, and data-retention verification.

**Exit criteria:** stable operation for a defined test period with documented latency, error, moderation, and false-positive metrics.

### Phase 7 — Public prototype beta

**Work:** public landing page, documentation, terms, privacy policy, safety policy, feedback channels, support process, and production monitoring.

**Exit criteria:** public users can use the product safely, points remain clearly non-financial, and operators can respond to abuse and outages.

### Phase 8 — Token-readiness research

**Work:** only after product evidence, model Solana settlement, legal review, token economics, custody, wallet recovery, and security audits.

**Exit criteria:** a documented decision—proceed, postpone, or abandon tokenization. There is no automatic requirement to launch a token.

## 7. Environments

Maintain separate environments:

- `local`: developer data and fake media;
- `test`: automated tests and seeded attack scenarios;
- `staging`: production-like infrastructure with non-production credentials;
- `alpha`: invite-only real users and points; and
- `production`: public prototype with controlled feature flags.

Never use production credentials, private user data, or real tokens in local or test environments.

## 8. Release and operations

Every release should include:

- versioned application build;
- database migration review;
- rollback plan;
- feature-flag status;
- security checklist;
- dependency scan;
- smoke tests;
- error and performance checks; and
- release notes.

Minimum operational controls:

- encrypted secrets management;
- least-privilege service accounts;
- automated backups and restore drills;
- rate limits and abuse throttles;
- content scanning and upload limits;
- uptime and queue monitoring;
- structured audit logs; and
- documented incident severity and response times.

## 9. Prototype success metrics

Track metrics by cohort and report methodology:

- time to first playable video;
- playback start success;
- median playback startup time;
- upload completion rate;
- seven-day creator return rate;
- meaningful watch sessions;
- feed diversity and creator concentration;
- comment and reaction abuse rate;
- false-positive reward holds;
- points issued per verified session;
- bot attack cost and success rate;
- moderation response time; and
- infrastructure cost per active user.

Do not optimize for raw watch time or raw engagement before trust and quality metrics are stable.

## 10. Prototype risks and mitigations

| Risk | Initial mitigation |
|---|---|
| Bot-generated engagement | Delayed points, caps, rate limits, risk scoring, audits |
| Copyright infringement | Takedown workflow, repeat-infringer policy, upload metadata and hashing |
| Harmful content | Pre-publication checks for high-risk categories, reporting, moderation queue |
| Reward inflation | Fixed points budget, journal replay, daily caps, no transferability |
| Feed manipulation | Versioned ranking, diversity constraints, suspicious-graph analysis |
| Data breach | Minimize data, encrypt secrets, isolate services, monitor access |
| Media cost growth | Upload limits, transcoding profiles, CDN caching, lifecycle policies |
| Vendor outage | Backups, exportable metadata, queue retry, documented recovery |

## 11. Definition of prototype complete

The prototype is complete when:

1. A new user can sign up and understand the points system.
2. A creator can upload and publish a short video.
3. A viewer can discover, watch, react, comment, and follow.
4. The feed and reward explanations are understandable and testable.
5. A user can see pending, verified, and rejected reward events.
6. Operators can moderate content and review suspicious activity.
7. The system has monitoring, backups, audit logs, and a rollback procedure.
8. No transferable token or blockchain dependency is required to operate the prototype.

## 12. Next implementation tasks

- Define the OpenTube visual identity and design tokens.
- Create the repository application scaffold.
- Add database schema and local seed data.
- Build the responsive app shell and home feed with mock data.
- Add the watch page and creator page.
- Add upload metadata and a fake processing pipeline.
- Add the points journal and reward explanation panel.
- Add automated tests for reward caps and replayable balances.
- Add CI and a staging deployment.
