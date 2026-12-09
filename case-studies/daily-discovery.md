# Daily Discovery: what faster loading didn’t tell us

*Marina Amaral (Caju) · Product Lead & Co-founder · October–December 2026

Daily Discovery gives people a small set of places to explore each day. When two people show interest in the same place, Meza can surface the match and help them make a plan. For any of that to happen, the feature has to load and people have to see it on Home. Those turned out to be two different problems.

| Reveal a match | See the place and make a plan |
| :---: | :---: |
| <img src="../assets/screenshots/daily-discovery-match-reveal.jpg" alt="Daily Discovery screen before revealing a shared place" width="240"> | <img src="../assets/screenshots/daily-discovery-match-place.jpg" alt="Shared place revealed with an option to make plans" width="240"> |

*Meza app screenshots showing what happens after a match.*

## Why were we reading the whole catalog for five places?

An infrastructure alert led to an AI-assisted investigation of what the app was actually doing in production. We found that even when someone already had five places selected for the day, the backend was rereading the entire catalog. The October fix fetched those five places directly and only read the catalog when it needed to make a new selection.

After the release, the median response time for a Daily Discovery request went from several seconds to about a tenth of a second. The slowest requests saw little change. That distinction mattered: opening an existing selection and building a new one were different jobs, and speeding up one didn’t tell us how the other was doing.

## A saved selection could still disappear from Home

In a separate incident, Daily Discovery disappeared after an error, even though the day’s selection had already been saved. Pulling to refresh didn’t bring it back. The recovery work let Home retry the feature on refresh, so a temporary error didn’t have to leave it missing.

We also looked at how much data we needed to build a new selection. Instead of retrieving every detail for every place, the backend could read the fields it needed to rank candidates, then fetch the full details for the places it chose. On the same test catalog, that returned about **98% less data** with the same candidate order. It did **not** reduce measured database reads.

## Were fewer people seeing it?

When promotions and Daily Discovery started sharing a carousel, I asked ChatGPT to help investigate usage in PostHog. About **60%** of feed sessions on earlier app versions recorded a Daily Discovery impression, compared with about **15%** on the later version we examined.

That was enough to investigate, but it wasn’t enough to blame the carousel. If a card failed to load, appeared on a later slide, or stopped recording impressions correctly, each could look like the same drop in PostHog.

My next step would be to check three things for people eligible to see Daily Discovery: did their selection load, where was the card placed, and did it actually come into view? Then I’d look at whether people who saw it started it. Each answer points to a different fix.

<details>
<summary>Measurement notes</summary>

- The October production release included other changes. Database reads fell across the release window, but that drop can’t be attributed to Daily Discovery alone.
- The November recovery and December data-retrieval work were separate changes. The December benchmark used the same sandbox catalog and showed no reduction in read capacity or pages. It did not establish a production latency gain.
- The impression figures are rounded and come from the December 4 PostHog report, covering November 6 to December 3, 2026. The versions were not randomly assigned. See the [product analytics case](product-analytics.md) for the broader investigation.

</details>

[Back to portfolio](../README.md)
