# Meta App Events: validating an integration beyond the happy path

**Growth measurement · SDK integration · Consent · Native builds · Validation**

November–December 2026 | Meza | Product Lead & co-founder

## Overview

The objective was to send meaningful product milestones to Meta for acquisition measurement. The integration needed to work across the actual app binaries and respect consent, without creating unnecessary analytics events or preventing a user from completing an action when analytics failed.

**My role:** I used ChatGPT to continue the investigation from technical reports and actual dashboard observations, participated in production configuration, and directed release scope. The individual coding-agent assignments and full original execution prompts are not established.

**Status:** successful local transmission and production configuration reported. The reviewed release candidate had not completed distributed-build validation or attribution acceptance.

## My decisions and trade-offs

The integration focuses on three explicit milestones: completed registration, first want-to-go and first meaningful action. The historical implementation uses durable authenticated eligibility and event state, preserves compatibility with older clients, and prevents analytics errors from blocking the product.

Automatic app and purchase logging were confirmed off in the production dashboard during the review. Broad automatic logging was not to be enabled merely to test installation. The business event, provider acceptance, correct native build and actual acquisition attribution are separate questions.

## How I used AI

The agent investigated whether the SDK initialization path prevented transmission. It tested delayed initialization, launch initialization after ATT authorization and an explicit test control in the complete development app. Each tested path received HTTP 200 with a successful provider response.

The original report explicitly limited that finding to local transport. The distributed build and visibility in the authenticated dashboard remained unverified. I supplied screenshots of the actual dashboard and asked for the next investigation handoff.

A subsequent release-preparation report identified missing production configuration. I asked how to set the necessary EAS variables; the November 26 review later reported that preflight passed.

This is the actual feedback loop: use agent evidence to narrow the problem, inspect the real product/provider state, then define the next validation step. A short request for the next prompt is not the substantive engineering prompt and is not presented as one.

## What we built

The recorded implementation combined meaningful business events, durable backend eligibility, consent-aware native SDK initialization and explicit pending/claim handling. The release review also corrected production compilation boundaries so development diagnostic controls and native probes would not appear in production bundles.

A compatible native binary is required for the SDK; an OTA cannot supply a missing native module. The review separated backend readiness from per-platform build and publication approval.

## Results and evidence boundaries

| Verification layer | Historical evidence |
| --- | --- |
| Local SDK transport | Three tested initialization paths accepted |
| Production EAS configuration | Preflight passed |
| Production JS diagnostic exclusion | Recorded bundle and compilation checks passed |
| Final native binary | Not generated during the November 26 review |
| Distributed business event delivery | Not established by the local receipts |
| Privacy and store acceptance | Separate outstanding gates at the review |
| Acquisition attribution or CAC impact | Not measured in available records |

The combined-release test totals include several initiatives and must not be represented as Meta-specific coverage. No claim of final public release, install attribution or marketing lift is supported.

## Supporting evidence

<details>
<summary>Documented event contract, eligibility and consent</summary>

Source: November 26 combined release review and project conversation records.

The recorded implementation targeted three explicit milestones: completed registration, first want-to-go action, and first meaningful action. It used durable backend state and authenticated pending/claim routes to track eligibility for new accounts, while preserving legacy clients and existing product actions.

| Milestone | Measurement intent |
| --- | --- |
| Completed registration | A new account actually created, not a signup button tap |
| First want-to-go | A confirmed early expression of intent |
| First meaningful action | A first qualifying interaction, distinct from passive opens |

The historical review describes environment- and consent-aware native initialization, compatibility with older accounts and clients, and analytics failures that do not block the product action. It explicitly avoided a backfill or new database table.

Automatic in-app logging and purchase logging were confirmed off in the production provider dashboard during the review. Broad logging was not to be enabled merely to diagnose installation. Consent and ATT behavior, platform differences and business event semantics are part of the contract, not incidental SDK settings.

The full original feature specification and prompt are not recovered. The above is a summary of documented implementation behavior, not a newly invented transcript.

</details>

<details>
<summary>Local technical investigation and next-step context</summary>

Source: Integração Meta E Feature Flag, November 25, and associated project conversation records.

## Local evidence

An agent compared three local SDK initialization paths with ATT authorized and automatic logging disabled. Its report described:

| Scenario | Reported provider response |
| --- | --- |
| Delayed SDK initialization | Accepted |
| Launch initialization after ATT | Accepted |
| Explicit test control in the complete development app | Accepted |

The report described real HTTP 200 responses with success=true. It also explicitly stated that the observation did not prove transport from the distributed TestFlight build. Access to the authenticated dashboard remained blocked.

That result rules out the claim that the tested initialization necessarily prevents transmission; it does not certify other environments, native builds or the visibility of a real business event.

## My intervention

I supplied a screenshot of the provider dashboard and asked for the next investigation handoff. The substantive next-step prompt has not been recovered; the local-versus-distributed evidence gap is what matters here.

A later release preparation report identified missing production client-token and event-enablement configuration. I asked how to configure those variables in the appropriate EAS production environment. The November 26 review subsequently reported that the configuration was re-read and passed preflight without exposing secret values.

## What still needed to be proved

- The final native binary contains the correct SDK and environment configuration.
- The distributed build transmits the intended events for an eligible account.
- The provider dashboard shows the intended source and event.
- Consent behavior is correct and analytics failures do not prevent the user action.
- Attribution connects the actual acquisition journey rather than treating any accepted event as install attribution.

The full next-step execution prompt and final provider evidence remain unavailable for this portfolio.

</details>

<details>
<summary>Original release-review findings, runtime compatibility and verification limits</summary>

Source: original November 26 combined release review, Pasted text(2).txt.

The historical review separated backend readiness from iOS and Android public-release approval. The backend candidate received a conditional technical GO; both mobile platforms remained NO-GO for public distribution. No deployment or distribution build was executed in that review.

## Build identity and runtime boundaries

Production configuration was re-read after the operator set the required values, and preflight passed without printing the token. The review distinguished the development build from the production app, environment, native identity, update channel and runtime.

A native SDK change requires a compatible native binary. A JavaScript OTA must not be sent to a runtime that lacks the required native module.

The review found development diagnostic controls and native probes still included in production compilation despite being disabled. It recorded a fix that excluded them at production bundle/native compilation boundaries while retaining development diagnostics. Production JS bundles and macro preprocessing were inspected; the final IPA and AAB still needed inspection.

## Verification scope

The review reports 4,700+ frontend tests across the combined release, 40+ focused diagnostic tests, and 70+ focused backend tests spanning startup, profile analysis and Meta. These are not all Meta-specific tests. The full backend run retained host-specific decoder failures and skipped tests.

## Release acceptance sequence

The original report required backend compatibility smoke checks, explicit per-platform build authorization, final binary inspection, TestFlight/Play internal distribution, physical-device testing, correct provider event ingestion and consent verification. Public store privacy disclosures, policy and Data Safety remained separate gates.

| Evidence | Historical status |
| --- | --- |
| Local SDK transport | Successful tested paths reported |
| Production EAS configuration | Preflight passed |
| Production JS diagnostic exclusion | Verified in recorded bundle checks |
| Final native binary | Not generated during review |
| Distributed-build business events | Not established by local receipts |
| Store privacy acceptance | Pending in review |
| Campaign effectiveness | Not measured |

The distinction is essential: accepted transport is technical evidence, not proof of acquisition attribution, lower CAC or marketing lift.

</details>

---

Sources: November 25 project conversation (Integração Meta E Feature Flag); November 26 combined release review. Full substantive original implementation prompt unavailable. No independent tests rerun. Confidentiality review required before public release.

[Back to portfolio](../README.md)
