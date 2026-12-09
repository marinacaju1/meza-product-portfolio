# Daily Discovery: reliability, infrastructure cost and user exposure

**AWS · Technical investigation · Performance · Product analytics**

October–December 2026 | Meza | Product Lead & co-founder

## Overview

Daily Discovery gives people a small set of places to explore each day. Its value depends on whether users actually see it, whether the experience is reliable, and whether the infrastructure work is proportionate to the value delivered.

This case follows three separate engineering investigations and a subsequent behavioral analysis. It does not claim that one optimization caused every observed change.

**My role:** I used AI to investigate the feature across infrastructure, application behavior and product analytics, including a direct request to examine PostHog usage and recent Home changes. Engineering reports establish specific implementations and findings, but not individual authorship of every change.

### The experience behind the feature

The screenshots below show the social payoff within Daily Discovery: revealing a place that two people have in common and offering an action to make plans together. This illustrates why the experience matters beyond completing a deck — it can help turn discovery into a real-world plan. It does not prove that users took that action, nor that the reliability and performance changes in this case caused an improvement in participation.

| Reveal the common interest | Turn discovery into a plan |
| :---: | :---: |
| <img src="../assets/screenshots/daily-discovery-match-reveal.jpg" alt="Daily Discovery social match before revealing the shared place; account details masked" width="250"> | <img src="../assets/screenshots/daily-discovery-match-place.jpg" alt="Shared place revealed with a planning CTA; account details masked" width="250"> |

*Actual app screenshots supplied in December 2026; third-party account details masked. These are the match/payoff screens, not the initial deck or a performance benchmark.*

## My decisions and trade-offs

The existing daily selection should be reused rather than reconstructed unnecessarily. When a new selection is needed, retrieval efficiency must not come at the expense of eligibility, ranking, legacy compatibility or complete data.

I also wanted to understand whether the feature was actually being seen after changes to Home, rather than relying on technical delivery alone.

## How I used AI

**October — AWS investigation.** A pasted Slack alert/error formed part of the investigation context. The read-only engineering report reconciled billing and CloudWatch observations, inspected archived production code and identified that existing-deck requests traversed the entire place catalog even when only five stored place IDs were needed. It established that an HTTP 304 did not eliminate this server-side work.

The report identified a previously deployed October 22 fix: catalog retrieval moved into new-deck generation, and existing decks retrieved their selected places directly. It did not propose that already-delivered fix as new work.

**November — reliability.** Daily Discovery disappeared from Home after a 503 despite evidence of a persisted deck. Local work included bounded refresh coordination, cancellation and request deduplication.

**December — selection efficiency.** A selection-specific reader retrieved only candidate-ranking fields and hydrated selected places afterward. The reported equivalence check preserved candidate inputs and order.

**December — behavioral analysis.** I asked ChatGPT to investigate PostHog funnels and clarified that the Home change was a shared carousel with promotions. The report found an exposure decline but warned that version alone could not isolate the carousel.

## What we built

```mermaid
flowchart TD
 A[Open daily discovery] --> B{Deck exists?}
 B -->|Yes| C[Read selected place IDs]
 B -->|No| D[Read selection-only fields]
 D --> E[Apply existing eligibility and ranking]
 E --> F[Persist selected IDs]
 F --> C
 C --> G[Hydrate place presentation]
 G --> H[Render discovery]
```

Conceptual diagram of the documented retrieval decisions, not an exact runtime sequence. The October existing-deck optimization and December projection are separate changes.

## Results

| Measurement | Observed change |
| --- | --- |
| October production median deck latency | ~98% lower, from several seconds to around 0.1 seconds |
| October production p95 deck latency | Broadly unchanged |
| October production daily read consumption | ~50% lower across the release window |
| December sandbox transferred bytes | ~98% lower |
| December sandbox read capacity | Unchanged |

The October release included other changes. The entire decrease in reads cannot be attributed to Discovery. The December optimization reduced returned data by approximately **98%** on the same sandbox catalog, without reducing measured read capacity or pages. A later deployment was recorded, but the smoke test did not exercise generation.

The December PostHog report found Discovery impressions in around 60% of feed sessions before the later version, versus around 15% on the later version. This is an observational finding, not proof that the carousel caused the decline.

## Supporting evidence

<details>
<summary>Original AWS investigation findings, measurement reconciliation and release comparison</summary>

Source: original read-only investigation report dated October 29, 2026 (saved as Texto colado(20261029-170631).txt - this is the pasted error message received in Slack channel). The extracts below retain original wording; infrastructure identifiers and account details are omitted. The full original user prompt is not available.

## Context

The investigation sought to explain unexpectedly large DynamoDB read consumption. The agent inspected frontend and backend repositories, archived deployed code, billing and CloudWatch metrics. No source files, infrastructure, application data or deployments were modified during the investigation.

## Actual investigation output

> Billing request units and CloudWatch consumed capacity are different measurements; their close agreement here is an observed reconciliation, not an assumed identity. Base-table metrics exclude GSI consumption, so those series were retrieved separately and added.

For the same billing cutoff, the report reconciled billed read request units and CloudWatch consumed capacity to within a tiny fraction of one percent. Production accounted for about 95% of measured reads; the object-type index represented roughly three-quarters of the account total. Absolute billing and traffic figures are omitted.

These are historical agent-reported internal measurements, not a new independent audit.

## Why the archived deployment mattered

The agent checked an archived production Lambda artifact against its recorded hash. It found that the existing-deck path loaded the complete place catalog even though only five already-selected places were needed.

> The catalog retrieval is a fully paginated Query against the object-type index, with object type = place. It is not a DynamoDB Scan.

The preceding quotation is adapted to remove internal index naming; it preserves the technical distinction. An HTTP 304 did not prevent the retrieval, because the service prepared the body before freshness was checked.

The report records that an October 22 production release moved catalog traversal into new-deck generation and used batch retrieval of stored IDs for existing decks. Before deployment, successful deck requests repeatedly traversed the catalog, including requests for existing decks.

| Historical measurement | Observed change |
| --- | --- |
| Median deck latency | ~98% lower |
| p95 deck latency | Broadly unchanged |
| Production reads/day | ~50% lower |
| Production API invocations/day | ~6% higher |
| Production reads/API invocation | ~53% lower |

Latency cohorts and daily capacity cohorts use different documented cutoffs. The release contained other changes, so the approximately 50% decrease in reads/day cannot be attributed entirely to Daily Discovery. The remaining high p95 is consistent with costly generation of new decks, not proof of its exclusive cause.

## Why this is more than a cost optimization

The investigation distinguished the deployed historical behavior from current repository code and isolated a remaining problem instead of proposing an already-shipped fix again. It also showed that a successful HTTP status or cache response is not evidence of efficient backend execution.

The original report recommended sampled per-request capacity telemetry, since aggregate metrics alone cannot establish exact endpoint-level attribution. That recommendation was not implemented by this read-only investigation.

</details>

<details>
<summary>Incident timeline, original agent report and selection benchmark</summary>

Sources: November 30–December 1 project conversation records and December 4 local repository-history audit (Texto colado.txt). These are distinct technical workstreams, not a reconstructed transcript.

## Incident: a persisted deck did not guarantee a visible module

The November 30 incident record showed a persisted deck and an HTTP 503, with a generation log appearing seconds later. These observations require correlation; the timestamps alone do not prove the exact causal order of internal operations.

The user-facing symptom was that Discovery disappeared from Home and explicit refresh did not recover it. The reported local correction included Discovery in pull-to-refresh and Home-tab double tap, deduplicated requests, cancellation and a bounded eight-second timeout. iOS scenarios were reportedly verified; Android acceptance was not established by the available record.

## Separate optimization: selection-only retrieval

The original December 1 report states:

> Implementei a leitura exclusiva para seleção do Daily Discovery. Ela preserva aliases e formatos legados, paginação, elegibilidade e ranking. A resposta completa continua usando a hidratação dos IDs selecionados; o leitor compartilhado, locks e histórico ficaram intactos.

The selection phase needed only the fields required to rank candidates. Full place presentation could be hydrated after selection. The change did not authorize altering ranking rules, dropping pagination or weakening existing persistence.

The later audit describes a full→projected→full comparison on the same unchanged sandbox catalog. Candidate inputs and order matched.

| Metric | Observed change |
| --- | --- |
| Returned bytes | ~98% lower |
| Pages | Unchanged |
| Read capacity | Unchanged |

**Approximately 98% less returned data; no demonstrated reduction in read capacity.**

Original December 1 report:

> O catálogo inteiro ainda é percorrido. Não há redução demonstrada de páginas ou capacidade, nem ganho de latência confirmado em produção.

More than 60 backend tests passed across eight suites. The first report said Node 22 validation remained pending after Node 24 checks. The later repository-history audit reports a repeat on Node 22 and a recorded production deployment; its release smoke did not exercise generation or establish production latency improvement. These describe different stages of verification, not contradictory final claims.

## What remains important

The projection must evolve with candidate-selection fields. Partial-page failures must reject the read rather than rank an incomplete population. Preserving candidate order and eligibility is part of correctness, not a performance detail.

I do not attribute this specific implementation to Claude Code or Codex without the original execution record. Earlier AI co-author trailers in the same feature do not prove the tool responsible for December's change.

</details>

<details>
<summary>PostHog exposure findings and recommended next investigation</summary>

Source: Meza-Home-Funnels.html, December 4, 2026. Fixed analysis window November 6–December 3, production events, São Paulo time. The figures below are from the saved analysis, not newly executed queries.

## Context of my request

I asked ChatGPT to investigate PostHog funnels across feed browsing, profiles, lists, promotions, onboarding and reasons for return. I clarified that the recent feed change was the promotions banner now sharing a carousel with Daily Discovery, not a wider redesign.

This mattered because an app version is not a precise record of what a user actually saw, particularly when OTA updates exist.

## What the report found

| App-version cohort | Feed sessions with a Discovery impression |
| --- | ---: |
| Earlier version | ~60% |
| Subsequent version | ~60% |
| Latest version in the historical comparison | ~15% |

In a small paired-user sample observed across the two later versions, average per-person exposure fell from roughly 65% to 10% of feed sessions. Most observed users experienced a decline. Exact cohort sizes and counts are omitted.

This is not a randomized comparison. The earlier loading issue, eligibility, completed decks, banner order, actual visibility, event firing and version/OTA differences could all influence the observation.

The saved report explicitly says:

> This warrants a tracking and rendering check. The comparison cannot isolate the carousel.

## What the AI recommended next

Record a Home render ID and layout revision, eligible modules, deck state and reason, slot/slide index, visible impression and tap. Link subsequent actions to the render. Compare eligible sessions across equivalent days, platforms and new versus returning users.

That is a recommendation from the analysis, not a confirmed instrumentation release or a product decision I have already accepted.

The full analytics investigation is documented in [Product analytics](product-analytics.md).

</details>

<details>
<summary>Sources, attribution and verification limits</summary>

| Artifact | What it supports | Limitation |
| --- | --- | --- |
| October 29 AWS investigation report | Billing reconciliation, historical deployment behavior, capacity and latency cohorts | Original user prompt not recovered; observations are agent-reported |
| November 30 incident summary | API failure, deck persistence and missing Home recovery | Full logs and investigation transcript unavailable |
| December 1 original agent report | Selection-only reader, controlled payload comparison and focused tests | Initial validation local; no production latency evidence |
| December 4 local history audit | Later Node 22 repeat and recorded production release | Smoke did not exercise generation; audit not independently rerun |
| December 4 Home analytics report | Version-level and paired-user exposure observations | Cannot isolate carousel causality |

The October fix, November recovery and December projection are separate changes. Do not combine their measured outcomes or credit all of them to a single agent or individual.

Earlier Claude and Cursor co-author records establish some AI involvement in this feature, but not the executor of the December projection. A complete user/AI/agent interaction history remains a priority.

Absolute infrastructure and business volumes are intentionally omitted. No private account IDs, AWS resource names, local paths or source code are reproduced in this case.

</details>

---

Figures are rounded; absolute infrastructure and business volumes are omitted. No full original October/December engineering prompt sequence recovered, no tests independently rerun, and no claim of measured retention or production latency gain from the December projection.

[Back to portfolio](../README.md)
