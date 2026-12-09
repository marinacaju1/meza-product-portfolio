# Product analytics: what counts as activation in Meza?

Marina Amaral (Caju) · Product Lead & Co-founder · December 2026

In Meza, people can mark a place as somewhere they want to go, have been, or love. Onboarding introduces those actions, but I wanted to know whether people found enough value to use them on their own.

In our December analysis, **about 83% of starters reached the onboarding completion event. About 25% went on to mark a place outside onboarding after that. Both figures use all starters and the same 24-hour window.** 

Finishing setup told me people had made it through the flow. I wanted to see what they did once the flow stopped asking.

## How I measured it

I connected Meza to PostHog and worked on the events behind those questions. I kept onboarding selections separate from successful marks made elsewhere in the app. Then I used ChatGPT to help build funnels, compare onboarding paths, and look at who came back.

Lists are a good example of why the event definitions mattered. Someone can open a list and mark a place with a swipe, without ever opening its profile. A funnel that requires a profile view would miss that person, and if someone opens a list and later marks an unrelated place, I don’t want to count that as a mark from the list. 

The analysis used a stricter check that matched the person, session, and place.

<img src="../assets/screenshots/list-quick-actions.jpg" alt="Meza list with swipe shortcuts to mark a place as visited or saved" width="260">

*People can mark a place directly from a list without opening its profile.*

## What I learned

**A first mark made independently was a useful signal.** Among users with a full week of follow-up, roughly half of those who marked a place on their first day outside onboarding came back within seven days, compared with about one in five who didn’t. People who make a mark may already be more interested in Meza, so this gave me something to test rather than a reason to assume that more marks would cause more people to return.

**I wouldn’t pick an onboarding winner from completion alone.** The two largest paths had different completion rates, but about the same share of people went on to mark a place independently. People chose their own paths, and the completion event could fire even when someone skipped. A path could look better on paper without helping more people find something worth marking.

## What I’d test next

I’d randomly show a small preview of local rankings on Home to people with little activity and keep Home unchanged for the comparison group. I’d measure how many people in each group make an independent mark within seven days and how many return on another day in that same window. I’d also watch whether the preview pulls people away from Daily Discovery. More marks on their own wouldn’t count as a retention win.

<details>
<summary>Data and measurement notes</summary>

- Source: December 4 PostHog analysis using production events from November 6 to December 3, 2026. Figures are rounded.
- The onboarding figures use all starters in the 24-hour funnel. The return comparison only uses people with seven complete days of follow-up. The queries used different test-account filters.
- The rankings experiment is a proposal. It has not been run. A separate [Daily Discovery case](daily-discovery.md) covers why the version data couldn’t isolate the effect of adding promotions to the carousel.

</details>

[Back to portfolio](../README.md)
