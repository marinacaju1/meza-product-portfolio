# Product analytics: using AI to understand what users actually do

**Product intelligence · PostHog · Activation · Retention · Experimentation**

December 2026 | Meza | Product Lead & co-founder

## Overview

I wanted to understand what people actually do in Meza: whether they browse the feed, discover places and lists, interact with other people, complete onboarding and return. More importantly, I wanted to know which early actions are associated with returning, rather than optimizing a completion metric in isolation.

**My role:** I defined the business questions, asked ChatGPT to investigate PostHog, and clarified the scope of recent product changes. The saved AI-assisted analytical report contains the findings and experiment recommendations. The complete query execution transcript is not available.

### The product surfaces behind the events

These examples show why I wanted to distinguish browsing a collection from taking a meaningful action. A person can organize their own lists, explore a list's places and act directly on a place using the swipe controls. A list open is therefore different from an independent place mark, and a direct mark need not follow a place-profile view.

| Organize and browse collections | Act on a place directly |
| :---: | :---: |
| <img src="../assets/screenshots/personal-collections.jpg" alt="Personal profile with created and saved place lists" width="250"> | <img src="../assets/screenshots/list-quick-actions.jpg" alt="List detail with swipe actions for visited and want-to-go; other user avatars masked" width="250"> |

*Actual app screenshots supplied in December 2026. They illustrate the product surfaces, not a PostHog report, an exact event trace, or proof of the measured funnel outcomes.*

## How I used AI

I asked for a connected analysis of navigation, meaningful actions, onboarding paths and return triggers, rather than a list of generic KPIs. When asked which feed change needed isolating, I clarified that the promotions banner had become a carousel shared with Daily Discovery.

The report used production events from November 6 through December 3, 2026, with explicit funnel windows, a mature seven-day cohort, and a stricter query matching person, session and place. It also examined app-version exposure and paired users who had used both versions.

## What the analysis found

| Product question | Historical reported evidence |
| --- | --- |
| Do people browse the feed? | ~50% of feed viewers scrolled within the one-hour funnel |
| Do they explore other profiles? | ~38% of profile viewers followed a user within one hour |
| Do they act beyond onboarding? | ~83% of starters completed onboarding; ~25% marked outside onboarding within 24 hours |
| Do list visitors act on a specific place? | ~34% of list-detail visitors marked the same place within 30 minutes in the matched query |
| Is early independent marking associated with returning? | ~50% returned, versus ~20% without that action |

Different queries use different windows and filters. These are not directly comparable conversion rates. The final comparison is observational, not evidence that prompting users to mark a place causes retention.

## My decisions and trade-offs

The original request distinguishes onboarding completion from useful subsequent behavior. The report showed that onboarding paths were self-selected, several cohorts were very small, and many completions were marked skipped. A winning variant could not be established on that basis.

I also wanted to investigate the effect of the feed change. The report found a sharp version-level drop in Daily Discovery exposure but could not isolate the carousel from loading, eligibility, event firing or OTA variation. That question is explored in the [Daily Discovery case](daily-discovery.md).

## From analysis to action

The AI proposed controlled tests rather than declaring that the observed correlations were causal:

- A saved-place reminder for eligible users, comparing a confirmed visited mark for a candidate within 14 days.
- A ranking preview experiment for users with little history, measuring independent marks and monitoring displacement of existing discovery actions.
- A randomized holdout for optional reminders, measuring seven-day opens and independent marks without disturbing transactional notifications.

These are recommendations in the saved report, not completed experiments or evidence of my approval.

## Supporting evidence

<details>
<summary>Original product question and feed clarification (verbatim recovered messages)</summary>

Source: Analyze user funnels, December 4, 2026. The available message excerpt below ends where the recovered record ends; it is not presented as a complete transcript.

> Can you explore posthog and let's create the user funnels for the main actions inside the app. I want to understand how users are navigating and taking action inside the app. Are they visiting promo events page? Are they scrolling through the feed? Are they browsing through other user profiles? Are they browsing through lists? Are they marking places outside of onboarding? Are they completing the onboarding? What's the difference between the onboarding paths that we created? Do we have one that converts more that users are more active? How can we analyze the triggers that are making users come back?

The assistant asked which feed change should be isolated. My original answer:

> the current feed, we havent deployed anything new except the promotions banner, which now makes a carousel with the daily discovery

This is the surrounding product context that determines how an analysis should be designed. My question was not simply "build funnels"; I wanted to connect the user journey with independent actions and repeat use, and investigate a specific recent change.

The resulting December 4 report uses a fixed production window (Nov 6–Dec 3, São Paulo time), nine editable funnels, path-specific onboarding analysis, repeat-open analysis, same-session/person/place checks, and proposed experiments. The actual query execution transcript is not recovered; the saved report is the evidence artifact.

</details>

<details>
<summary>Saved funnel, onboarding and return-cohort results</summary>

Source: Meza-Home-Funnels.html, December 4, 2026. Production, November 6–December 3, São Paulo time. These are historical reported results, not current metrics.

## Funnels

The saved funnels count ordered unique people with the default PostHog test-account exclusion. Steps may span entities or sessions within the funnel window. Each rounded percentage uses the initial step as denominator; underlying counts are omitted.

| Journey | Observed outcome |
| --- | --- |
| Feed depth, 1h | ~50% scrolled |
| Promotions, 1h | ~11% opened the page; ~3% clicked a promotion card |
| Daily Discovery, 1h | ~7% started; ~5% completed |
| Lists, 1h | ~56% opened a place; ~20% marked outside onboarding |
| Other profiles, 1h | ~38% followed |
| Onboarding, 24h | ~83% completed; ~25% marked outside onboarding |

The report also included search, map and pre-auth funnels. The saved figures do not necessarily prove that the same entity opened was the one marked. The stricter query matched person, session and place within 30 minutes: roughly one-third of list-detail visitors marked that place at least once. Direct swipe marks bypassing place pages are outside that measure.

## Onboarding quality rather than completion alone

The report assigned the first observed intent within 24 hours. Return outcomes used only starters with seven complete subsequent calendar days.

The two larger intent paths, Discover and Free, showed broadly similar independent marking rates (around one-quarter of starters), despite different completion behavior. Smaller paths are described qualitatively rather than publishing unstable percentages or exact counts. Return outcomes use the mature cohort, not all starters.

Intent is self-selected and samples are small. The report observed that Free went directly to completion and most current completion events had skipped=true. It recommended validating exit semantics before interpreting completion as value. No winning onboarding variant can be established from these figures.

## What brings users back?

Around 40% of observed app openers returned on another observed day. Nearly 90% of first opens on return days were tagged organic; transactional and campaign notifications accounted for most of the remainder. Organic means no more specific source was recorded, not proof of a particular motivation.

Among a mature cohort with seven days of follow-up, independent marking on day zero was associated with roughly 50% returning, versus 20% without that action. Motivation and other factors may explain both outcomes; this is an association, not evidence that inducing a mark causes retention.

The custom queries did not apply the same test-account filter as the saved funnels. Identity stitching, guests and missing events are additional limitations.

</details>

<details>
<summary>Detailed proposed experiments and acceptance measures</summary>

The December 4 report moved beyond describing activity to recommending two bounded tests. These are AI-generated proposals from the saved report, not completed experiments or proof that I approved them.

## Saved-place reminder

The report observed that only a small fraction of saved person/place pairs were reopened in the following week, and about 1% received a visited mark. These are app declarations, not verified physical visits.

Proposal: select a place saved at least seven days earlier that remains on the user's want-to-go list and is not marked visited. Ask whether they have been there; support a visited response, continuing intent and dismissal. Preserve the saved state when appropriate and avoid inferring a date.

Randomize eligible users once between existing Home and the reminder, selecting a candidate in both arms before exposure. Primary proposed outcome: proportion of assigned users marking the candidate visited within 14 days through any route. Also measure dismissals, reversals, new saves, Discovery starts and subsequent active days.

## Ranking preview

The report proposed a permanent Explore destination for rankings and a compact Home preview for people with little history, while keeping the existing Home experience as control. The suggested outcome was any independent mark within seven days per assigned user, with guardrails for total actions, list usage, Discovery starts and time to first action.

The report recommended sequential tests at current traffic levels, a predefined minimum useful lift, full follow-up and uncertainty reporting even if inconclusive.

## Notification return

For a causal test, the report proposed holding back one optional reminder among randomly assigned eligible people and comparing seven-day opens and independent marks regardless of notification taps. Transactional notifications should remain unchanged.

## Why this belongs in the portfolio

My original request asked about navigation, meaningful action, onboarding quality and return triggers. The saved AI-assisted analysis delivered actual cohort definitions, rounded outcome rates, limitations and proposed experiments. This is direct evidence of using AI for product intelligence, even though the experiments are not yet validated.

</details>

---

Source: December 4 project conversation and Meza-Home-Funnels.html. Historical report, not newly executed queries. Private project links and query payloads omitted. Exact internal counts are intentionally omitted; percentages are rounded and small cohorts are described qualitatively.

[Back to portfolio](../README.md)
