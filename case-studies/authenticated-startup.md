# Authenticated startup: removing the social graph from the critical path

**Mobile architecture · Performance · API design · Technical investigation**

August–November 2026 | Meza | Product Lead & co-founder

## Overview

The more places and lists someone accumulated, the more work their app had to do before it could even navigate to Home. That is precisely the wrong scaling behavior for a product that wants to retain its most engaged users.

**My role:** I used AI-assisted technical investigation and development to understand and address the startup dependency. A subsequent local Git audit attributes implementation changes to my recorded identity group, but the complete original user prompt and individual code authorship are not established.

**Status:** compact endpoint implementation and historical production endpoint measurements recorded; end-to-end launch performance and retention impact not established.

## My decisions and trade-offs

The solution should remove unnecessary relationship hydration from the authentication path, not delete data that other screens need. Older clients still need the full profile contract. The backend must be ready before the new mobile client is distributed.

The existing Home loading condition was preserved so that authentication improvements could be measured separately from content-loading changes.

## How I used AI

The August read-only agent investigation traced application bootstrap, authentication, routes, API calls, backend profile services, repository operations, list metadata and image loading.

It found two distinct problems:

- Startup waited for a full profile aggregate containing lists, marked places and the follow graph.
- Profile-list rendering had its own per-list follower-count request fan-out and image/rendering pressure.

The agent initially recommended a smaller isolated removal of unused work before a broader contract split. November production traces subsequently documented profile restoration taking roughly 13–16 seconds and one navigation of around 30 seconds, alongside connection-pool exhaustion and a client retry.

The later engineering work targeted the critical path rather than treating all slow screens as one issue.

## What we built

```mermaid
flowchart LR
 subgraph Before
 A[Restore session] --> B[Full profile aggregate]
 B --> C[Lists and relationships]
 B --> D[Marked places and other collections]
 C --> E[Navigation]
 D --> E
 end
 subgraph After
 F[Restore session] --> G[Compact own-user read]
 G --> H[Navigation]
 H --> I[Load collections on demand]
 H --> J[Load Home data independently]
 end
```

The additive compact session endpoint reads the identity and scalar fields needed for navigation. Deferred consumers load relationship collections separately, visible saved-state checks use bounded batches, and authentication-generation guards protect against stale responses after account changes.

Conceptual diagram, not an exact runtime call sequence.

## Results

| Evidence | Result |
| --- | --- |
| Largest controlled fixture | Thousands of modeled database requests → one |
| Six sandbox simulator starts | One compact session request, zero full-profile requests, zero retries per start |
| Larger sandbox account | Over 99% smaller response in the larger sandbox comparison |
| Six recorded production compact reads | ~0.5 KB, ~0.2–0.5 seconds |

These are different evidence types, not interchangeable metrics. The fixture is modeled work, not measured AWS capacity. The production observations are endpoint latency, not complete launch time.

A separate production-configured simulator run still took around 10 seconds to the first activity card. The investigation identified a remaining nearby-data dependency. This is why measuring navigation, feed readiness and actual visibility separately matters.

## Supporting evidence

<details>
<summary>Original August code investigation and alternatives</summary>

Source: saved read-only investigation transcript dated August 22, 2026, Markdown(20260822-161118).md colado. The original user request is missing; this is the agent's actual investigation output, not a newly generated prompt.

The agent checked the branches and working trees, then traced frontend bootstrap, auth context, routes, API wrappers, backend profile service, repository reads, profile-list metadata and image behavior. Both checkouts were clean on their development branches. No production/AWS/database calls or edits were performed.

## What the agent found

> A clear separation is emerging: /profile is an oversized bootstrap aggregate (lists, all follow graph entries, marked-place system lists, and popular lists), whereas profile-list display adds a separate per-list follower-count fan-out. The latter is a confirmed list-level N+1 and is not caused by ListCard itself.

The audit identified blocking font loading, sequential bootstrap tasks, token restoration and an optional refresh-token request before full profile hydration. Routing remained hidden until the aggregate completed. The aggregate contained data beyond what initial navigation required.

The profile-list screen had a different problem: one follower-count request per displayed user-created list, and non-virtualized card rendering with multiple cover images. A visually slow profile and slow authenticated startup therefore did not automatically have the same cause.

## Options considered in the historical report

| Proposed change | Target | Trade-off |
| --- | --- | --- |
| Remove unused popular-list branch from startup aggregate | Reduce unnecessary startup work | Audit consumers before changing an existing contract |
| Virtualize profile card rendering | Reduce rendering and image pressure | Header and scroll behavior need verification |
| Return follower counts with list summaries | Remove per-list request waterfall | Count freshness and contract compatibility |
| Split profile/session payload | Make startup independent of the social graph | Coordinate frontend and backend consumers |

The August report recommended starting with the smallest isolated change: remove an unused popular-list branch, measure before/after, then broaden the payload split if warranted. This was a recommendation, not a confirmed implementation at that time.

## Why the investigation mattered

The agent distinguished backend fan-out from client rendering, and a code-path finding from measured production latency. The November work could build on this understanding rather than indiscriminately rewrite startup or blame image loading.

</details>

<details>
<summary>November session contract and compatibility trade-offs</summary>

Source: December 4 local repository-history audit and November 26 combined release review.

Production traces summarized by the audit documented profile restoration taking roughly 13–16 seconds, SDK connection-pool exhaustion and a client retry. One navigation took around 30 seconds. These are reported trace observations, not a population-wide latency distribution.

## Architectural decision

An additive session endpoint returns the own-user identity and scalar fields needed for navigation with one user read. Relationship collections move to the screens that actually consume them. Visible saved-state checks use bounded batches. Existing full-profile responses remain compatible with older app versions.

```mermaid
flowchart LR
 subgraph Before
 A[Restore session] --> B[Full profile aggregate]
 B --> C[Lists and relationships]
 B --> D[Marked places and other collections]
 C --> E[Navigation]
 D --> E
 end
 subgraph After
 F[Restore session] --> G[Compact own-user read]
 G --> H[Navigation]
 H --> I[Load lists and collections on demand]
 H --> J[Load Home data independently]
 end
```

Conceptual dependency diagram derived from the records, not exact runtime call order.

## Product trade-offs

The goal is to remove graph-dependent work from authentication, not eliminate the cost of all profile data. Deferred screens still need their own latency and capacity measurements. Shared in-flight requests and authentication-generation guards protect retries and account changes; a response from an obsolete session must not overwrite the active session.

The new client depends on the additive backend contract, so deployment order matters: backend first, compatibility smoke checks, then mobile distribution. Older app versions must still work.

The existing Home loading condition was deliberately preserved in the recorded change so remaining delays could be measured separately.

</details>

<details>
<summary>Fixture models and observed HTTP/simulator measurements</summary>

Sources: November 26 combined release review and December 4 local repository-history audit. All figures are historical reported results; no tests were rerun for this portfolio.

## Controlled fixture model

| Fixture | Legacy modeled work | Compact modeled work |
| --- | --- | --- |
| Small | Hundreds of read requests | One |
| Larger | Thousands of read requests | One |
| Largest | Thousands of read requests | One |

These are modeled database requests for specified fixtures, not actual AWS consumption or measured production latency. The model illustrates how the session contract removes growth in relationship-collection work.

## Actual sandbox HTTP and simulator observations

The November 26 review records six iOS simulator cold starts, three each on two existing sandbox accounts. The measurement begins at JavaScript session restoration, not at the tap on the app icon.

| Observation | Reported outcome |
| --- | --- |
| Session restoration | Roughly 0.2–0.4 seconds |
| Navigation ready | Roughly 0.2–0.4 seconds |
| Compact response | Roughly 0.5 KB |
| Legacy response | Varied substantially with account size |
| Session requests per launch | One compact request, no full-profile request or retry |

For the larger sandbox account, the compact HTTP response took roughly 0.2–0.3 seconds versus around 2–3 seconds for legacy retrieval. The sandbox accounts were much smaller than the largest production accounts in the investigation.

Deferred profile and list screens reportedly loaded through separate requests without calling the full profile endpoint in the observed checks.

## Recorded production endpoint evidence

The December 4 audit reports six production compact reads returning roughly 0.5 KB in 0.2–0.5 seconds. A separate production-configured simulator run still took around 10 seconds to the first activity card, with a remaining nearby-data dependency.

That is why the compact endpoint result must never be advertised as a 200 ms app launch. It proves a narrower improvement in the session path, not complete Home readiness.

</details>

<details>
<summary>Home dependency instrumentation, actual launch timeline and release limits</summary>

Source: November 26 combined release review and December 4 repository-history audit.

## A concrete launch timeline

One sandbox simulator launch recorded the following elapsed times from JS restoration:

| Milestone | Elapsed |
| --- | ---: |
| Restore settled | ~0.4 s |
| Navigation ready | ~0.4 s |
| Home mounted | ~0.5 s |
| Feed data available | ~4.3 s |
| Home gate opened | ~4.4 s |
| First activity card visible | ~24 s |

The final observation included user scrolling. It is not 24 seconds of network loading. Other launches without a scroll did not emit the first-card milestone.

The review distinguished a slow feed, a slow nearby dependency and an empty feed in controlled tests. In six observed sandbox starts, feed was the last dependency; that does not establish which dependency dominates for larger production accounts.

## Measurement design

The recorded instrumentation connects restoration, navigation, Home mount, feed, location, nearby, discovery, categories, permissions, the gate and actual content visibility with a common launch identifier and monotonic clock.

The report proposes comparing milestone distributions by platform and build, plus attempts and outcomes. Missing first-card observations may mean empty content, error, navigation elsewhere or no scrolling. They must not be silently treated as zero or as fast launches.

## Validation and release boundaries

Focused checks covered HTTP authentication, shared request behavior, transient errors, expired/forged tokens and deferred consumers. The combined November review also found and corrected a guest CTA regression. That is a release-wide finding, not proof of a startup-specific regression rate.

The November review did not execute deployment or final native distribution. The later audit records production endpoint observations, but native-device acceptance, broad cohort distributions and retention impact are not established here. The combined release suite was not fully green; host-specific backend failures and pre-existing frontend type errors were documented.

The evidence supports removing a graph-dependent startup dependency and verifying the compact endpoint. It does not support claiming a universal app-launch speed, quantified retention lift or proportional cloud-bill reduction.

</details>

---

Sources: August 22 read-only startup/profile audit; November 26 combined release review; December 4 local repository-history audit. Agent-reported historical results, not a new audit or proof of individual authorship of every change. No full original execution prompt recovered. Confidentiality review required before publication.

[Back to portfolio](../README.md)
