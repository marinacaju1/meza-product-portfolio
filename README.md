# Building and growing Meza with AI

**Marina Amaral (Caju) · Product Lead & Co-founder**

Hey, I'm Marina, but most people call me Caju. I'm a Product Lead and co-founder of [Meza](https://www.meza.social), a bootstrapped consumer app for discovering bars, restaurants and experiences through people.

I use AI extensively to build software, but software engineering isn't the objective. It gives me the ability to investigate a product problem, understand the technical constraints, turn a decision into a working solution and verify what happens next.

This is the story of how I've been building, operating and evolving a real consumer product: from its early launch and community growth to establishing the measurement, experimentation and operational foundations that make continuous improvement possible.

| Discover nearby places | Organize places | Decide where to go |
| :---: | :---: | :---: |
| <img src="assets/screenshots/community-map.jpg" alt="Community map with place activity and a selected place card" width="225"> | <img src="assets/screenshots/list-progress.jpg" alt="A curated list with visited-place progress and social proof" width="225"> | <img src="assets/screenshots/verified-place-pizza.jpg" alt="Verified place profile with photos, categories and rating information" width="225"> |

*Actual Meza app screens supplied in December 2026. Selected account details are masked where applicable. These illustrate the product experience, not a before-and-after performance comparison.*

## From launch to a growing community

August–November 2026 · Reported historical growth

| Registered accounts | November active-user growth | Place interactions | Distinct places marked |
| :---: | :---: | :---: | :---: |
| **1,200+** | **~45% MoM** | **10,000+** | **3,000+** |

In its first months, Meza developed an active community discovering, organizing and sharing places. As the community grew, my priorities evolved from launching the core experience to improving activation, retention, discovery relevance, reliability and operational efficiency.

*Rounded historical figures from the November performance report; registrations are not downloads. Growth is not attributed to AI or any individual feature. Detailed business counts are intentionally omitted.*

## 1. Starting with a product vision

Meza exists to answer a recurring question: **Where can I go out today?**

Our ambition isn't to create another map or review directory. It's to help people make better real-world decisions through recommendations, lists and lightweight contributions from other people. A mark can express a place someone knows, wants to visit or loves; it doesn't automatically constitute a recommendation or a verified visit.

As a co-founder, I wanted the product to encourage discovery and meaningful participation rather than maximize passive screen time. That direction became a documented product constitution, guiding what we build and what we deliberately avoid.

The early experience gave users the ability to organize places, discover other people's activity and lists, and build a personal record of their interests. As the community grew, the question became: how do we make those existing contributions more valuable to the next person who opens Meza?

<details>
<summary><strong>Explore more of the actual product experience</strong></summary>

### Making community contributions useful

Rather than asking only for a star rating, the experience gives people lightweight ways to express what a place is good for, share practical tips, and optionally describe spending and perceived value. These signals can help someone make a more informed decision about where to go.

| Describe the occasion or atmosphere | Learn from other people | Capture practical feedback |
| :---: | :---: | :---: |
| <img src="assets/screenshots/community-categories.jpg" alt="Category selection sheet for community contributions" width="225"> | <img src="assets/screenshots/community-tips.jpg" alt="Place tips with ratings, spending, value feedback and photos; account identifiers masked" width="225"> | <img src="assets/screenshots/visit-spend-feedback.jpg" alt="Optional spending per person and perceived value questions" width="225"> |

### Helping people act on a discovery

Verified place profiles bring official venue information together with community and network signals. Promotions and events give people another practical reason to explore places, and connect discovery back to a specific venue. These screens show the experience; they do not establish conversion, merchant ROI, or revenue impact.

| Verified profile and social proof | Discover promotions and events | Explore a venue's offer |
| :---: | :---: | :---: |
| <img src="assets/screenshots/verified-place-social-proof.jpg" alt="Verified venue profile with menu, reservation, ratings and place marks" width="225"> | <img src="assets/screenshots/promotions-discovery.jpg" alt="Promotions and events directory with city and category filters" width="225"> | <img src="assets/screenshots/place-promotion.jpg" alt="Promotion and delivery information inside a verified place profile" width="225"> |

</details>

## 2. Making the product measurable

I connected Meza to PostHog and worked on the event instrumentation because I needed to understand how people actually experience the product, not just how many accounts are created.

The August 28 technical audit documents the mobile PostHog integration alongside Firebase Analytics. The September 2 backend audit confirms a separate server-side analytics provider. The business analytics guide and event catalog establish a shared measurement vocabulary for the product and the agents working on it.

Some examples of the measurement decisions that matter:

| Product question | Instrumentation decision |
| --- | --- |
| Are people returning? | Separate application opens from explicit logins. |
| Are users finding value after onboarding? | Separate onboarding selections from successful independent place marks. |
| Do people discover places through lists? | Preserve source, entity identity and relevant context from discovery to downstream action. |
| Are users taking meaningful actions? | Track successful mutations, not merely button taps, except when the tap is the defined event. |
| Do notifications create useful visits? | Separate opens, destination views and attributed downstream actions. |
| Can we trust the data? | Label environment and version, preserve guest anonymity, document known instrumentation gaps. |

PostHog became the primary product-reporting source.
The important part wasn't just installing an SDK. It was **deciding what behavior means and making that meaning available to the business.**

By December 4, I could ask ChatGPT to investigate actual PostHog data across onboarding, feed, lists, profiles, promotions and reasons for returning. The resulting analysis distinguished completion from independent action and correlation from causation.

[Explore the actual analytics investigation →](case-studies/product-analytics.md)

## 3. Creating a safe way to experiment and deliver

As development accelerated, I needed a way to test changes without disrupting existing users or contaminating production data.

I established a separate sandbox workflow for development and validation. An early read-only environment audit identified an important risk: selecting a different deployment stage alone did not guarantee isolation, because physical resources were driven by environment configuration. 

The August 28 technical audit and September 2 backend records document the resulting environment model:

- Separate mobile development identity and backend sandbox targeting.
- Environment-specific database tables, media storage, authentication configuration, guest identity and search index.
- Explicit deployment targets and safeguards against accidental live deployments.
- Development and production analytics separation, with QA-specific capabilities treated separately.
- Test and release gates that distinguish code readiness from permission to deploy or publish.

This foundation lets me use AI-assisted development to explore and implement product changes while keeping live-user impact a deliberate decision. Feature availability can remain disabled even when code is included in a release.

[Read how I manage agent context and development boundaries →](context-engineering.md)

## 4. Making problems visible before they become invisible friction

I connected backend error reporting to Slack because we needed to know when the product was failing, rather than waiting for someone to tell us.

The September 2 backend audit documents structured HTTP failure logs, request correlation IDs, CloudWatch alarms, SNS and an infrastructure alert handler forwarding alerts to Slack.

```mermaid
flowchart LR
 A[Backend failures] --> B[Structured logs and request IDs]
 C[Infrastructure alarms] --> D[SNS]
 D --> E[Alert handler]
 E --> F[Slack alerts]
 B --> G[AI-assisted investigation]
 F --> G
 G --> H[Product and engineering response]
```

The goal is to investigate failures with evidence: what happened, whether it affected users, which part of the system was involved, and what a proportionate fix looks like.

For example, an October infrastructure investigation reconciled AWS billing with CloudWatch consumption and traced unnecessary catalog retrieval in Daily Discovery to a historical deployed artifact. A later incident investigation examined why the feature could disappear from Home despite a persisted daily selection.

This is where AI-assisted technical investigation becomes a product leadership capability: **I can reason about user impact, reliability and cost together instead of treating them as unrelated engineering issues.**

[Read the Daily Discovery infrastructure and reliability investigation →](case-studies/daily-discovery.md)

## 5. Turning product questions into execution

Once the product had real activity and the foundations to investigate it, my work shifted toward making the experience more relevant, useful and reliable.
The decisions below illustrate how a product need becomes an engineering initiative. 

| Product need | Execution | What the evidence establishes |
| --- | --- | --- |
| Help people discover locally relevant places through community activity | [Community rankings](case-studies/community-rankings.md): city and category eligibility, shared ranking state and visible social proof | Local verification and focused regression results; production impact unconfirmed |
| Understand activation and reasons to return | [Product analytics](case-studies/product-analytics.md): PostHog funnels, cohort comparisons and experiment proposals | ~50% vs ~20% observed return for early independent marking cohorts; not causal lift |
| Make recurring discovery reliable and proportionate in cost | [Daily Discovery](case-studies/daily-discovery.md): recovery, bounded data retrieval and exposure investigation | ~98% reduction in transferred bytes in a controlled sandbox comparison; read capacity unchanged |
| Protect returning users' experience as their collections and connections grow | [Authenticated startup](case-studies/authenticated-startup.md): remove full social-graph hydration from session restoration | A small sample of production compact responses of roughly 0.5 KB in 0.2–0.5 seconds; not full app-launch latency |
| Make existing contributions feel recognizable and shareable | [AI-powered Profile Analysis](case-studies/ai-powered-profile-analysis.md): evidence-grounded generation, structured outputs and explicit privacy controls | Captured model request and engineering verification; production disabled in the historical review |
| Establish meaningful acquisition measurement | [Meta App Events](case-studies/meta-app-events.md): durable event semantics, consent-aware native integration and verification | Successful local transport and preflight reported; campaign attribution and distributed-build acceptance not established |

Each linked case is self-contained. The detailed prompts, investigation reports and technical evidence are available in expandable sections, not required reading to understand the decision.

## 6. Preparing for growth without losing discipline

The November results demonstrate growing reach and community activity. However, they do not prove that activation, retention or unit economics are solved - and I know that. 

As the product grows, I want to use our existing community signals to improve relevance, make the first useful action easier, and establish stronger reasons to return. At the same time, I want our infrastructure and release processes to remain sustainable for a bootstrapped endeavour.

The documented roadmap favors explainable rules and existing behavioral evidence before investing in more advanced recommendation models. 
The December analytics report proposed saved-place reminders, ranking previews and optional notification holdouts. These are opportunities to validate, not completed experiments - yet.

My priorities are to **connect product exposure to successful actions**, distinguish return behavior from notification opens, measure changes with appropriate comparison groups, and monitor performance and cost alongside engagement.

## How AI expands my ability to lead

```mermaid
flowchart TD
 A[Understand users and product evidence] --> B[Identify opportunity and make decisions]
 B --> C[Investigate and execute with AI]
 C --> D[Validate behavior reliability and impact]
 D --> A
 E[Context and specifications] -.-> C
 F[Sandbox and release safeguards] -.-> C
 G[Analytics and operational monitoring] -.-> D
```

I use ChatGPT for product discovery, strategy, specifications and analytical investigation; Claude Code and Codex for technical investigation, planning, implementation and validation. I also interact directly with coding agents as technical findings change product decisions.

The tools are not the strategy, but they increase my ability to execute it all the way around.

[My actual AI workflow](how-i-work-with-ai.md) · [Context Engineering](context-engineering.md)

---

**Evidence and attribution:** This is a founder's retrospective, supported by my own account of the work, historical project documents, agent reports and saved analytical outputs. The detailed cases distinguish my decisions from agent recommendations and reported engineering results. I do not claim sole authorship of every implementation, independent reproduction of the historical tests, or causality from observational metrics. AI is helping me steer this ship, and I'm not in any way trying to hide that. 


[Portfolio](https://www.marinacaju.com) · [LinkedIn](https://www.linkedin.com/in/marinaamaral/)
